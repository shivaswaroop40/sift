---
id: fa675f62cc
title: Kubernetes v1.38 adds alpha node conditions for reporting drain progress
original_title: "Kubernetes v1.38: Reporting Node Drain Progress"
url: https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2027-01-01"
published_at: "2026-12-31T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - kubectl
  - node-lifecycle
  - drain
  - alpha-feature
  - blog
why_read: >-
  The original has the condition transition table, the jsonpath command to inspect the conditions,
  and the permissions and failure modes to plan around.
rank: 6
interest_score: 6.3
depth_score: 6
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Kubernetes v1.38 adds an alpha feature that lets kubectl drain publish its progress as node conditions. Two conditions carry the signal, DrainInProgress and Drained. Reporting is off by default. Set KUBECTL_DRAIN_NODE_CONDITIONS=true to enable it. kubectl updates the pair as the drain runs, with reasons KubectlDrainStarted, KubectlDrainCompleted and KubectlDrainFailed. kubectl uncordon clears both with the reason KubectlUncordoned.

The conditions give dashboards, maintenance controllers and other automation a shared signal for node lifecycle state. Until now a drain was visible only through command output, cordoning and pod evictions, and nothing said clearly whether a drain was ongoing or complete. The work sits under Specialized Lifecycle Management, which also defines conditions for planned maintenance, active maintenance and graceful node shutdown.

Caveats apply. Drained=True means only that the criteria chosen for that drain invocation were met, not that the node has no pods or is ready for termination. Publishing uses the node status subresource, so the user needs patch permission on nodes/status, separate from the permission to cordon. Reporting is best effort. A failed status update prints a warning and preserves the drain result, and a host failure can leave a stale DrainInProgress=True. Programs that use the kubectl drain library must configure the helper's ConditionReporter to publish anything.
