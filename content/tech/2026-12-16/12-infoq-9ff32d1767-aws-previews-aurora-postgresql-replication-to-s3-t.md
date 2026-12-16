---
id: 9ff32d1767
title: AWS previews Aurora PostgreSQL replication to S3 Tables in Iceberg format
original_title: AWS Previews Aurora PostgreSQL Integration with S3 Tables
url: >-
  https://www.infoq.com/news/2026/12/postgresql-s3-tables-integration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-16"
published_at: "2026-12-15T10:00:00.000Z"
authors:
  - Sergio De Simone
comments: null
tags:
  - aurora
  - postgresql
  - s3-tables
  - iceberg
  - cdc
  - aws
  - news
why_read: >-
  The original spells out the replication configuration options, schema evolution behaviour and an
  independent latency test, plus the open-source streambed alternative.
rank: 12
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

AWS has released a preview of a fully managed integration between Amazon Aurora PostgreSQL and Amazon S3 Tables. Data replicates continuously in the open Apache Iceberg format. After an initial synchronisation, change data capture streams inserts, updates and deletes. Replication can be scoped to a database, schema or table, with an option to exclude sensitive fields such as personally identifiable information. Schema changes, including added, dropped or renamed columns and new tables, propagate automatically.

For teams running Aurora, this removes the need to build and maintain an ETL pipeline into the lake. Dweep Sharma, the AWS software development manager leading the project, says the design keeps the impact on the primary database low. Replicated data lands in Iceberg, so Athena, Redshift, EMR, Aurora or any Iceberg-compatible engine can query it for reporting and OLAP workloads.

AWS says replicated data appears in the target within minutes of a transaction commit. An independent test by Suzuky Ryo gives firmer numbers. The integration became active about five minutes after creation, and later inserts, updates, deletes and added columns with no default values showed up in Athena queries in under two minutes.

The integration is still in preview. AWS's version may be the simplest route, but the open-source streambed offers similar replication built on Iceberg, DuckDB and Parquet, supports the Postgres wire protocol, and lets you inspect, replace or self-host any part of the stack.
