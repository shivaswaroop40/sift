---
id: c4134fa0c1
title: AWS previews copy-on-write Aurora PostgreSQL branches and zero-ETL replication into Iceberg
original_title: AWS gives AI coding agents their own PostgreSQL playgrounds
url: >-
  https://www.theregister.com/databases/2026/12/03/aws-gives-ai-coding-agents-their-own-postgresql-playgrounds/5314246
source: The Register
kind: news
section: infrastructure
date: "2026-12-04"
published_at: "2026-12-03T18:48:00.000Z"
authors:
  - Lindsay Clark
comments: null
tags:
  - aws
  - aurora
  - postgresql
  - iceberg
  - database-branching
  - ai-agents
  - news
why_read: >-
  You get the preview scope, regions and pricing model for Aurora branching, plus a sense of how AWS
  frames it against Databricks Lakebase, though the analyst quotes are broad.
rank: 6
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

AWS is previewing two Aurora PostgreSQL features. The first creates isolated copy-on-write branches of a database, each with its own serverless compute and endpoint, so changes can be tested against production data without touching production or other branches. It is available for Aurora PostgreSQL 17 and later in Ohio, Frankfurt and Mumbai.

The second continuously replicates Aurora data into S3 Tables as Apache Iceberg tables within minutes. AWS says it handles schema changes and table maintenance. The tables can be queried from Athena, EMR, Redshift and other compatible engines. AWS positions this as removing customer-built replication pipelines.

Billing covers the serverless compute used and the data changed in each branch. Branching itself is not charged. AWS pitches branches as sandboxes for AI coding agents, and says the endpoint scales down when the agent is idle.
