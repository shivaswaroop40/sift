---
id: 98f7ef7d39
title: DuckLabs previews DuckDB Scales, a distributed mode that ran TPC-H at 100 TB in 57 seconds
original_title: "DuckDB Scales: DuckDB for the Long-Tail of Workloads"
url: https://ducklabs.com/news/2026/12/01/duckdb-scales
source: Lobsters
kind: community
section: infrastructure
date: "2026-12-01"
published_at: "2026-12-01T17:50:44.000Z"
authors:
  - ducklabs.com via eatonphil
  - ducklabs.com via eatonphil
comments: https://lobste.rs/s/aqpucu/duckdb_scales_duckdb_for_long_tail
tags:
  - duckdb
  - distributed-systems
  - object-storage
  - tpc-h
  - iceberg
  - query-engines
  - community
why_read: >-
  You get the architecture of a file-based, stage-by-stage exchange on object storage, and the Q1
  scaling numbers, which are useful for judging how far this design goes.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

DuckLabs has announced DuckDB Scales, an extension that runs DuckDB queries across many nodes. It is in preview in Amazon Athena, with open source release planned for the first half of 2027. Data sits in object storage in DuckLake or Iceberg format. A coordinator splits the plan into stages, and workers run self-contained SQL tasks.

Workers exchange intermediate results as files on object storage, never directly. That makes failed tasks safe to rerun, since tasks are idempotent with at-least-once delivery. A speculative mode also runs the whole query on one local DuckDB process and starts the cluster plan seconds later. The first to finish wins.

On TPC-H at scale factor 100,000 (100 TB of CSV, about 866 billion rows), 256 Graviton4 workers gave a median query time of 57.1 seconds. A single-node run a year earlier had a median of 1.19 hours. Q1 scaled from 37.5 seconds on 64 workers to 11.1 seconds on 256, at 84% efficiency.

These are the vendor's own numbers, on S3 Express One Zone, with a single benchmark. The comparison also uses different hardware, and the post gives no cost figures. The source text is truncated before the availability details.
