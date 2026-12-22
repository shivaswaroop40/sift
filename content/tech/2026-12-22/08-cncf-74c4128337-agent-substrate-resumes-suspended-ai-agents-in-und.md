---
id: 74c4128337
title: Agent Substrate resumes suspended AI agents in under 500ms without touching the scheduler
original_title: "Beyond one Pod per Agent: Inside Agent Substrate on Kubernetes"
url: https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-22"
published_at: "2026-12-21T17:59:47.000Z"
authors:
  - Abdel Sghiouar (CNCF Ambassador)
comments: null
tags:
  - kubernetes
  - ai-agents
  - actor-model
  - sandboxing
  - cncf
  - blog
why_read: >-
  You get the full request wake-up and suspend flow, component by component, plus the exact split
  between etcd and PostgreSQL state.
rank: 8
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Agent Substrate, a CNCF Sandbox project, replaces the one-Pod-per-agent pattern with an actor execution plane layered on standard Kubernetes. Infrastructure resources such as WorkerPool and SandboxConfig stay as CRDs in etcd, while high-churn actor state lives in PostgreSQL behind a separate gRPC API. The project reports resuming sandboxed agents in under 500ms at over 500 activations per second, with demos running roughly 250 stateful actors across 8 worker pods.

The design targets a real mismatch. Agents spend most of their life waiting on model inference, tool calls, or human replies, yet they hold session state and run untrusted model-generated code. One Pod per session wastes idle compute, pressures kube-apiserver and etcd with state transitions, adds seconds of cold-start latency per turn, and churns PersistentVolume attach cycles. The two-store split keeps autoscaling, RBAC, taints, and NetworkPolicy working as platform teams expect.

CreateActor never touches the scheduler. It inserts a suspended row in PostgreSQL pointing at a golden snapshot captured from an immutable ActorTemplate. An inbound request hits atenet-router, an Envoy proxy with an ext_proc processor, which parks it and calls ResumeActor. The control plane claims a warm worker in PostgreSQL, the atelet DaemonSet restores the snapshot from node-local disk or object storage, and atunnel forwards the request over mTLS. SuspendActor checkpoints, uploads, wipes the sandbox, and returns the worker to the pool.

Isolation is mandatory. Every actor is treated as untrusted, plain Linux containers are not supported, and workers run gVisor or microVM sandboxes. The performance figures come from the project's own multiplexing demos, not an independent benchmark. The source text is also truncated before the full sandbox controls are described.
