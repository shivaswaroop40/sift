---
id: 4debca1ea3
title: Safe Operating Model gains an evidence duty at each agent enforcement ring
original_title: The platform must account for what its agents do
url: https://www.cncf.io/blog/2026/12/15/the-platform-must-account-for-what-its-agents-do/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-16"
published_at: "2026-12-15T12:30:00.000Z"
authors:
  - William Rizzo (Kairos Maintainer | CNCF Ambassador) & Kasper Borg Nissen (CNCF
  - AAIF Ambassador)
comments: null
tags:
  - agentic-ai
  - kubernetes
  - spiffe
  - observability
  - audit
  - blog
why_read: >-
  The post maps each enforcement ring to concrete tooling, including SPIRE, Linkerd, agentgateway
  and OpenFeature, and shows where evidence capture fails.
rank: 11
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

In a CNCF post and a KubeCon North America 2026 session, William Rizzo and Kasper Borg Nissen extend the Safe Operating Model with an explicit evidence responsibility at each enforcement ring. Their argument is that agent execution graphs emerge at runtime, so knowing what an agent was permitted to do does not establish what it actually did. Evidence must be attributable to a verified identity, the applicable policy and the business execution, and must outlive changes to the agent, its configuration and the infrastructure.

This matters in regulated environments. When an action is investigated, the organisation must show which identity acted, what authority it held, which rules were evaluated and how the outcome was authorised. Instrumenting enforcement points extends observability beyond system health and performance, giving an account of agentic execution that does not depend on the agent's own description of its behaviour.

The reference implementation, a fictional motor insurer called Northstar Insurance, runs on Kubernetes. Autonomous settlement is permitted up to €6,000, human approval is required above that, and payments above €50,000 are prohibited. SPIFFE and SPIRE issue short-lived workload credentials, and the gateway records the authenticated identity. OpenFeature and flagd set the autonomy level without a new agent image or prompt, falling back to assisted mode when the flag cannot be evaluated.

The implementation has gaps. NetworkPolicy on the default CNI drops egress traffic silently, so Northstar's egress denials leave no record; Cilium with Hubble would capture them, but the flows would need export to durable storage. Record-level data authorisation in the data ring was not implemented. The authors also note that policy records should reference the policy version, since the configuration in effect today may differ from what governed an earlier transaction.
