---
id: 958fac55fb
title: Kubernetes v1.38 puts the whole workload-aware scheduling core into beta
original_title: "Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta"
url: https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-18"
published_at: "2026-12-17T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - scheduling
  - kube-scheduler
  - gang-scheduling
  - preemption
  - podgroup
  - blog
why_read: >-
  You get the KEP-by-KEP graduation table, the feature gates to enable, and the exact behaviour
  changes to check before upgrading from v1.37.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

Kubernetes v1.38 graduates topology-aware scheduling and the CompositePodGroup API to beta. They join gang scheduling and workload-aware preemption, beta since v1.37, so the whole workload-aware scheduling core is in beta for the first time. The Job integration is beta; the Deployment integration is new in alpha. GA was planned for this release but slipped to v1.39 with preemption work still in progress. Every feature gate, and the scheduling.k8s.io/v1beta1 API group, is disabled by default.

The release is mostly about making existing behaviour dependable. PlacementFeasible is now a configurable extension point, so out-of-tree plugins can add their own feasibility rules for PodGroups, and GangScheduling no longer implements Permit. Topology-aware scheduling no longer evaluates every possible placement, so it stays fast in large clusters. When a group fails, each Pod's PodScheduled condition just points at the group, and the PodGroup's PodGroupInitiallyScheduled condition reports the details once, including how close a gang got to minCount. A new PodGroupError reason separates configuration problems from capacity problems.

Before upgrading, remove GangScheduling from the plugins.permit.enabled list in any custom KubeSchedulerConfiguration, or kube-scheduler fails to start. Dashboards and alerts that filter scheduler_queued_entities or scheduler_queue_incoming_entities_total by the type label need updating, since the label is now called entity. Controller authors should give each runtime PodGroup a fresh name, because the scheduler identifies groups by namespace and name, and a same-name replacement with a different scheduling policy can place Pods according to the wrong policy.
