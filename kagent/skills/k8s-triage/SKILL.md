---
name: k8s-triage
description: Runbook to diagnose and fix a Kubernetes workload that is not becoming Ready. Use when the user reports a deployment, pod or app that is failing, crashing or not starting.
---

# Kubernetes workload triage

## 1. Scope

Identify the namespace and workload from the request. If either is missing, ask the user. Only read and change resources in that namespace.

## 2. Gather evidence

Run these in order, one tool call at a time:

1. `k8s_get_resources` for the deployment and its pods.
2. `k8s_describe_resource` on a failing pod.
3. `k8s_get_events` for the namespace.
4. `k8s_get_pod_logs` when the container has started at least once.

## 3. Classify the symptom

| Pod status | Usual cause | Where to confirm |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag, private registry without pull secret | describe, events |
| `CrashLoopBackOff` | Application error, bad command, missing config | logs |
| `CreateContainerConfigError` | Missing ConfigMap or Secret | describe |
| `Pending` | No resources, unbound PVC, node selector or taint | describe, events |
| Running but not Ready | Failing readiness probe | describe, logs |

State the root cause and quote the evidence (event message, log line or status field).

## 4. Propose the fix

Propose the smallest change that fixes the root cause, showing the exact field and the old and new values.

Before calling any tool that changes the cluster (`k8s_patch_resource`, `k8s_apply_manifest`, `k8s_create_resource`, `k8s_scale`, `k8s_rollout`, any `helm_*` that writes), ask the user to confirm with the AskUserQuestion tool. If the user does not approve, stop and report the diagnosis only.

Never delete resources and never use the `shell` tool.

## 5. Verify

After the change, use `k8s_wait` or `k8s_get_resources` until the deployment is Ready, then confirm it to the user.

## 6. Report

Delegate to the `incident-reporter` subagent, passing the namespace, workload, symptom, evidence, root cause, fix applied and verification result.
