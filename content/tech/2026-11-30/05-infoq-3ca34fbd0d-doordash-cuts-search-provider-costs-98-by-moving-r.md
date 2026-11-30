---
id: 3ca34fbd0d
title: DoorDash cuts search-provider costs 98% by moving retrieval out of the LLM call
original_title: DoorDash Cuts LLM Search Costs by 98% by Decoupling Retrieval from Reasoning
url: >-
  https://www.infoq.com/news/2026/11/doordash-decoupled-search/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-11-30"
published_at: "2026-11-30T14:55:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - llm
  - search
  - mcp
  - caching
  - cost-optimisation
  - doordash
  - news
why_read: >-
  The original has the benchmark figures, the cache and routing design, and the cases where native
  search still won, which help in judging whether the savings transfer to your workload.
rank: 5
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

DoorDash built Decoupled Search Grounding (DSG), an MCP-compatible gateway that separates evidence retrieval from model reasoning. It reports search-provider costs falling from $7.90 to $0.11 per 1,000 general retail queries, and from $10.37 to $0.146 for long-tail queries. These figures exclude model inference costs.

Accuracy held up. On 7,988 retail queries, DSG with Gemini Flash and Serper scored 93.90%, against 93.40% for native Google search grounding. On 2,335 synthetic long-tail queries it scored 87.79%, against 87.62%. The evaluation covered five models, three public benchmarks and DoorDash's production query intent workload.

Each request is normalised, checked against exact and semantic caches, then routed to a provider only on a miss. Failed or timed-out providers trigger fallback to another. YAML adapters add HTTP providers without code changes. Telemetry records provider choice, cache outcomes, retrieval depth, latency and cost.

The gains have limits. Native search did better on FreshQA, which tests freshness-sensitive questions. DoorDash also lists multi-hop reasoning and third-party provider reliability as open problems. The warm-cache result, a 99.4% hit rate, reflects a best-case setup.
