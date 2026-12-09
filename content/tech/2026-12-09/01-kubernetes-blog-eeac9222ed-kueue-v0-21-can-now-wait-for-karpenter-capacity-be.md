---
id: eeac9222ed
title: Kueue v0.21 can now wait for Karpenter capacity before admitting a workload
original_title: "Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers"
url: https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-09"
published_at: "2026-12-08T18:00:00.000Z"
authors: []
comments: null
tags:
  - kueue
  - karpenter
  - kubernetes
  - capacitybuffer
  - batch-scheduling
  - autoscaling
  - blog
why_read: >-
  The post gives the admission flow, the minimal config and the specific gaps in Karpenter's status
  reporting, which help you judge whether the alpha is usable for GPU batch queues.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Kueue v0.21 adds an alpha CapacityBufferACC admission check. Kueue reserves quota, creates a CapacityBuffer for the workload's Pods, and admits the workload only once Karpenter reports room for them. If capacity does not arrive before a configurable timeout, Kueue releases the quota, requeues the workload and retries later.

Until now Kueue could admit a job while no nodes existed for it. Quota is a budget, not capacity. On an autoscaling cluster the Pods sat Pending and held quota that other workloads could have used. Distributed training is worse, because early workers idle on expensive accelerators while the rest wait for nodes.

Kueue already handled this for Cluster Autoscaler through ProvisioningRequest. Karpenter does not implement that API, so Karpenter clusters had no equivalent. Setup needs Kueue v0.21, Karpenter v1.14, and alpha feature gates on both. A CapacityBufferConfig names the managed resources, such as nvidia.com/gpu, and an optional timeoutSeconds.

The limitations are real. Karpenter can report that a buffer has room while its new nodes are still starting. It does not say whether missing capacity is temporary or impossible, so Kueue waits until the timeout instead of rejecting. Kueue also deletes the buffer once the Pods are created. Upstream changes are proposed for each.
