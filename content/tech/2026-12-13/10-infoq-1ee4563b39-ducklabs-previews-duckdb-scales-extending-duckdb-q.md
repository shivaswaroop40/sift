---
id: 1ee4563b39
title: DuckLabs previews DuckDB Scales, extending DuckDB queries across many nodes
original_title: DuckLabs Extends DuckDB Across Many Nodes with DuckDB Scales
url: >-
  https://www.infoq.com/news/2026/12/ducklabs-db-scales/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-13"
published_at: "2026-12-13T15:59:00.000Z"
authors:
  - Robert Krzaczyński
comments: null
tags:
  - duckdb
  - duckdb-scales
  - athena
  - aws
  - distributed-queries
  - benchmarks
  - news
why_read: >-
  The original details the stage-based execution model, the speculative execution path for small
  queries, and the full 100 TB benchmark breakdown by worker count.
rank: 10
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

DuckLabs has released DuckDB Scales, an extension that runs a single analytical query across many nodes while keeping DuckDB's SQL dialect. It is available as a preview in Amazon Athena, with an open-source release planned for the first half of 2027. Data stays in object storage such as Amazon S3, in formats like DuckLake or Iceberg. A coordinator splits an optimized logical plan into stages, and workers run SQL tasks on specific input files, exchanging intermediate results as files on shared storage rather than talking directly.

The numbers matter at lake scale. On a 100 TB dataset with 866 billion rows on Graviton4 EC2 servers, an aggregation query took 37.5 seconds with 64 workers, 21.1 seconds with 128, and 11.1 seconds with 256, a 3.38× speed improvement. DuckLabs reports scanning at about 54 billion rows per second. With 256 workers, average query time was 57.1 seconds, against 1.19 hours for a single-node DuckDB setup a year earlier.

The design trades direct communication for storage. Because workers exchange intermediate results as files, failed tasks can be retried. Tasks are idempotent, with at-least-once delivery and duplicates discarded after the first commit. Speculative execution protects small queries. The full query starts on a single DuckDB process beside the coordinator, and the distributed plan starts a few seconds later. Whichever finishes first wins and the other run is cancelled.

Availability is Athena-first. DuckLabs says focusing on one managed environment lets it harden the distributed engine before a broader release, and that Scales targets the long tail of queries over lake datasets that can exceed a petabyte. Athena already runs Trino and Spark, so Scales adds a third engine choice for serverless analytics. Self-hosted users wait for the open-source release.
