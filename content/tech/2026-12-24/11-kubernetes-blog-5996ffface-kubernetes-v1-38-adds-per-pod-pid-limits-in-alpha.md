---
id: 5996ffface
title: Kubernetes v1.38 adds per-pod PID limits in alpha
original_title: "Kubernetes v1.38: Per-Pod PID Limits in Alpha"
url: https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-24"
published_at: "2026-12-23T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - pid-limits
  - cgroups
  - kubelet
  - sandboxing
  - blog
why_read: >-
  The original gives the full API examples, the cgroup verification steps, and the exact constraints
  on values, node support and resize behaviour.
rank: 11
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Kubernetes v1.38 adds an alpha feature that lets a Pod set its own process ID limit through spec.resources.limits.pids, behind the PerPodPIDLimit feature gate. The kubelet enforces the lower of the pod's limit and the node's podPidsLimit. If a pod requests 8192 on a node capped at 4096, the kubelet applies 4096 and emits a PIDLimitCapped warning event.

This closes a gap in the node-level cap that has existed since Kubernetes 1.14. podPidsLimit applies equally to every pod on a node, so operators had to choose between containing untrusted workloads and giving infrastructure pods headroom. With per-pod limits, an AI agent sandbox can be capped at 512 PIDs while a log collector on the same node keeps the full 4096 node budget.

The feature is narrow. pids is a limit-only resource, and the API server rejects requests.pids and container-level values. Valid values run from 128 to 16384. Nodes must run Linux with cgroup v2; cgroup v1 and Windows nodes reject pods that set limits.pids. The scheduler does not bin-pack on the value, QoS class is unaffected, and the limit cannot be changed with in-place resize.

The kubelet declares PerPodPIDLimit in node.status.declaredFeatures when the gate is enabled, and the scheduler places pods that set limits.pids only on nodes that support it. This avoids scheduling a pod onto a node where the kubelet would reject it at admission. The gate must be enabled on both the kube-apiserver and the kubelet.
