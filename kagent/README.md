# kagent POC

Proof of concept of [kagent](https://kagent.dev) 1.0.2: an on-call SRE agent that diagnoses and fixes a broken Kubernetes workload, with human approval and full OpenTelemetry observability.

## Why study this?

AI agents are moving from chat windows into infrastructure. Platform teams will be asked to run, secure, observe and pay for them. kagent treats agents as Kubernetes resources, so the skills an SRE already has (CRDs, Helm, RBAC, GitOps, Prometheus) apply directly.

## Why was it created and what problem does it solve?

Agents built with ad hoc scripts and SDKs are hard to operate: no standard deployment, no isolation, credentials spread across code, and no visibility into cost or behavior. kagent (created by Solo.io, now a CNCF sandbox project) solves this by:

- Declaring agents, models, tools and network access as CRDs.
- Running each agent turn in an isolated gVisor sandbox (Agent Substrate) with snapshot and resume.
- Injecting credentials at an egress gateway, so API keys never enter the sandbox.
- Exposing agents through A2A and MCP, so other agents and automations can call them.
- Exporting traces, logs and metrics through OpenTelemetry.

## Similar tools

| Tool | Focus | Difference from kagent |
|---|---|---|
| [k8sgpt](https://k8sgpt.ai) | Scans the cluster and explains problems | Analyzer, not a general agent runtime |
| [HolmesGPT](https://github.com/robusta-dev/holmesgpt) | AI root cause analysis for alerts | Investigation focused, runs as a CLI or service |
| [Botkube](https://botkube.io) | ChatOps for Kubernetes | Chat interface first, agents are secondary |
| [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) | Managed runtime to deploy and operate agents (isolated sessions, tool gateway, identity, memory, observability) | Managed AWS service, not Kubernetes native or self-hosted |
| LangGraph, CrewAI | General agent frameworks | Libraries: you build deployment, isolation and observability yourself |

## How does it work?

```mermaid
flowchart LR
    client["MCP client<br/>(Claude Code)"] -->|invoke_agent| ctrl
    subgraph cluster["Kubernetes cluster"]
        ctrl["kagent controller<br/>(A2A + MCP API)"]
        subgraph substrate["Agent Substrate"]
            actor["sre-agent actor<br/>gVisor sandbox<br/>Claude Code + k8s-triage skill"]
            egress["egress gateway<br/>(credential injection)"]
        end
        tools["kagent-tools<br/>(MCP server: k8s, helm, prometheus...)"]
        app["demo-app<br/>(ImagePullBackOff)"]
        otel["OTel collector"] --> tempo["Tempo"] & loki["Loki"] & prom["Prometheus"]
        prom --> grafana["Grafana"]
    end
    ctrl -->|create / resume session| actor
    actor -->|MCP tool calls| tools
    tools -->|get, describe, patch| app
    actor --> egress -->|API key added here| anthropic["Anthropic API"]
    ctrl & actor & substrate -.->|OTLP| otel
```

The resources in this repo:

| File | Kind | Purpose |
|---|---|---|
| `model-config.yaml` | ModelConfig | Anthropic model, API key from a Secret |
| `harness.yaml` | Harness | Runs agents with Claude Code on the Substrate worker pool |
| `agent-template.yaml` | AgentTemplate | System prompt, `k8s-triage` skill, MCP tools, subagent |
| `incident-reporter-template.yaml` | AgentTemplate | Subagent that writes the incident report |
| `agent.yaml` | Agent | `sre-agent`: binds the template to the harness |
| `skills/` | Skill + Dockerfile | Triage runbook, shipped as an OCI image |
| `demo/demo-app.yaml` | Deployment | App with an intentional image tag typo |
| `observability/` | Helm values, dashboard | Tempo, Loki, kube-prometheus-stack, OTel collector, Grafana dashboard |

## Use case: on-call SRE agent

1. `demo-app` is deployed with the image tag `nginx:1.27-alpne` and stays in `ImagePullBackOff`.
2. An MCP client (Claude Code) calls `invoke_agent` on `sre-agent`, simulating an automation.
3. The agent follows the `k8s-triage` skill: gets the deployment, describes the pod, reads events, finds the typo.
4. Before patching, it asks for confirmation (`AskUserQuestion`), and the session waits in `input-required`.
5. After approval, it patches the image, waits for the rollout and hands the findings to the `incident-reporter` subagent.
6. Traces, token usage, tool calls and sandbox metrics show up in Grafana (dashboard `kagent: agentes e plataforma`).

## Pros and cons

**Pros**

- Agents are declarative and GitOps friendly (CRDs, Helm).
- Strong isolation: gVisor sandbox per agent, egress allowlist enforced at DNS and HTTP level.
- API keys are injected by the gateway and never reach the agent.
- Reusable building blocks: templates, skills, MCP servers, subagents.
- Callable from anything that speaks MCP or A2A.
- Observability built in with OpenTelemetry (tokens, latency, tool calls, sandbox lifecycle).

**Cons (found during this POC)**

- `kagent-tools` runs as cluster-admin by default.
- With the Claude harness, an agent gets every tool of an MCP server, and approval applies per server, not per tool.
- Claude Code runs with its own permission system disabled inside the sandbox.
- Git and S3 skill sources fail during the golden snapshot build on 1.0.x ([#3865](https://github.com/kagent-dev/kagent/issues/3865)). Workaround: OCI images.
- Sandbox errors are only visible in worker logs, not in the Agent status.
- Upgrading from 1.0.0 to 1.0.2 with `--reuse-values` fails; `--reset-then-reuse-values` is required.
- Young project: fast moving APIs (`v1alpha3`) and docs that lag behind releases.
