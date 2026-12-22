---
id: 2ce8647bd7
title: Pinterest rebuilds Guardian abuse platform, cutting indexed columns from 20K to 1K
original_title: Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns
url: >-
  https://www.infoq.com/news/2026/12/pinterest-guardian-v2-abuse/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-22"
published_at: "2026-12-21T14:36:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - pinterest
  - abuse-detection
  - starrocks
  - apache-flink
  - apache-iceberg
  - streaming
  - news
why_read: >-
  The original details the StarRocks table design, the GSQL translation layer and how Pinterest runs
  30-day replay on Iceberg.
rank: 2
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Pinterest has rebuilt Guardian, its real-time abuse detection platform, replacing a monolithic core with separate execution paths for interactive analytics, continuous event processing and historical replay. The new stack uses StarRocks, Apache Flink and Apache Iceberg. Pinterest reports the effective column scale of indexed datasets fell from 20K to 1K, and some feature-discovery queries now run in under a second, down from several seconds.

The old design combined interactive queries, continuous processing and backfills in one core, so workloads could not scale independently and query or indexing failures disrupted abuse investigations. The legacy asynchronous database had also grown to hundreds of terabytes outside standard data governance. Splitting the workloads addresses both problems and aligns Guardian with Pinterest's wider data infrastructure.

A Java service built on ANTLR4 translates GSQL queries into backend-specific SQL, routing analytics to StarRocks and continuous processing to FlinkSQL, so analysts keep a single query-to-action workflow. Stream splitting and pruning reduce data sparsity by dividing enriched events into narrower event-family streams. Replay runs on Iceberg datasets fed by the Voracity V2 Kafka pipeline, covering up to 30 days of history with the same FlinkSQL execution model.
