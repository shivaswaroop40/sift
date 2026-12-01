---
id: 4c7a415764
title: AWS puts DuckDB into Athena and plans it as the SQL engine across its analytics services
original_title: Faced with AI agent quack-up, AWS embraces Duck
url: >-
  https://www.theregister.com/ai-and-ml/2026/12/01/faced-with-ai-agent-quack-up-aws-embraces-duck/5313745
source: The Register
kind: news
section: infrastructure
date: "2026-12-01"
published_at: "2026-12-01T18:03:35.000Z"
authors:
  - Thomas Claburn
comments: null
tags:
  - aws
  - duckdb
  - athena
  - analytics
  - ai-agents
  - sql
  - news
why_read: >-
  You get AWS's stated reasoning for moving from cluster engines to single-node DuckDB for agent
  workloads, and the timeline for services and open-sourcing.
rank: 10
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

AWS is integrating DuckDB into Athena, its serverless SQL query service, with the feature now in preview. AWS says queries beyond 100 GB cost 50 percent less and run twice as fast as on Athena engine version 3, which is based on Trino and Presto. These are AWS's own figures. AWS also says it acquired DuckLabs.

AWS's reasoning is that AI agents query data differently from people. An LLM splits a complex question into sub-questions and runs them in parallel. AWS argues that many small parallel queries suit a single, well-used node. VP Mai-Lan Tomsen Bukovec says single cloud node power has risen 50x between 2007 and 2026, while Spark dates from 2010, when clusters were needed for large queries.

For multi-node queries, AWS has a plugin called DuckDB Scales, also in Athena preview. AWS plans to release it as open source when the Athena DuckDB engine is generally available in 2027. DuckDB is also due in Amazon EMR and Redshift, with more services planned next year. Tomsen Bukovec called the choice of DuckDB as the universal SQL engine for AWS analytics a big bet.
