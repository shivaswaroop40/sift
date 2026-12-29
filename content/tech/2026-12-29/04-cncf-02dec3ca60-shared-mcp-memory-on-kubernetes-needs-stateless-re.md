---
id: 02dec3ca60
title: Shared MCP memory on Kubernetes needs stateless replicas, leases, and metadata guards
original_title: >-
  Running shared MCP memory for coding agents on Kubernetes: Stateless replicas, lease coordination,
  and guardrails
url: >-
  https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-29"
published_at: "2026-12-29T12:00:00.000Z"
authors:
  - Mohammad Lareb Zafar
  - ClickHouse
comments: null
tags:
  - kubernetes
  - mcp
  - coding-agents
  - rate-limiting
  - network-policy
  - blog
why_read: >-
  Concrete YAML-level settings for running shared MCP servers on Kubernetes, from lease-based
  migrations to replica-aware rate limits and metadata-guard policies.
rank: 4
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

A ClickHouse engineer has published, on the CNCF blog, the patterns behind a shared MCP memory and code-indexing service for coding agents on Kubernetes. The core choice is keeping session state out of pod memory. With MCP's Streamable HTTP transport, every pod behind a standard Deployment serves any request, so there are no sticky sessions. Rollouts use maxUnavailable 0 and maxSurge 1, and a CPU-based autoscaler with a 600-second stabilization window scales down at most one pod every 120 seconds.

The central claim is that shared agent memory needs no new orchestration paradigm. Standard Kubernetes primitives work once coordination, scaling, and boundary details are right. That matters when coding agents stop being a laptop plugin and become a platform service. The requirements shift to rolling upgrades without dropping sessions, tenant and secret isolation, background indexing that never starves interactive calls, and traces tying a slow query to the agent call that caused it.

Horizontal scaling brings a rate-limiting trap that the post resolves with replica-aware local buckets. Each replica heartbeats every 10 seconds and divides the deployment-wide refill rate by the live replica count, while keeping full burst capacity on every pod. Dividing burst across 50 replicas falsely rejects roughly a quarter of legal requests. Singleton jobs such as schema migrations run under a storage-backed lease, with a 15-minute startup probe budget so cold boots are not crash-looped.

Configuration drift gets explicit handling. Each replica heartbeats a fingerprint of must-match settings plus an HMAC of the root secret, and a drifted pod fails readiness and answers with 503 CONFIG_DRIFT so retries land on healthy pods. A metadata-guard NetworkPolicy blocks instance metadata CIDRs such as 169.254.169.254/32, so SSRF cannot scrape node credentials. Compiler-backed indexing moves off web pods into a StatefulSet with per-worker cache volumes deleted on scale-down.
