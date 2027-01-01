---
id: 4d0f906e82
title: DBTrail adds PostgreSQL support, reports 10.5 times faster than a streaming replica
original_title: DBTrail Uses DuckDB and Parquet for PostgreSQL Analytics
url: >-
  https://www.infoq.com/news/2026/12/dbtrail-postgresql-analytics/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2027-01-01"
published_at: "2026-12-31T19:52:00.000Z"
authors:
  - Renato Losio
comments: null
tags:
  - postgresql
  - duckdb
  - parquet
  - olap
  - logical-replication
  - news
why_read: >-
  The original spells out the replication setup, the WAL retention cost, and the benchmark
  conditions behind the 10.5x claim.
rank: 7
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

DBTrail has added PostgreSQL support to its open source reporting tool. Logical replication keeps a near-real-time copy of production data in Parquet files, queried through DuckDB and exposed through a PostgreSQL-compatible endpoint for reporting tools. It supports PostgreSQL 15 to 18, including Amazon RDS and Aurora. In a CH-benCHmark run of 22 analytical queries, reports were 10.5 times faster than on a PostgreSQL streaming replica of the same size, with the copy typically five seconds behind production.

This moves analytical work off the database that takes the orders. Read-only queries run against the Parquet copy through a separate endpoint, so they do not compete with application writes. Setup needs no extensions or schema changes, and the copy retains previous row versions, so accidental UPDATE or DELETE operations can be recovered without restoring a backup.

Steve Shaw, founder of HammerDB, highlights the results. With 200 warehouses and six hours of sustained transactional activity on identically sized AWS Graviton3 instances, total query execution time fell from 18 minutes to one minute. A maximum age can be configured for the copy; a report that would read older data then runs on the database instead.

The trade-offs are operational. Enabling logical replication requires wal_level = logical, which needs a PostgreSQL restart, plus a publication and a replication slot. The slot retains WAL until DBTrail consumes the changes, so its disk usage should be monitored. The CH-benCHmark results are not official TPC results. Alternatives include replicating to ClickHouse or querying exported data with DuckDB, which differ in freshness and operational complexity.
