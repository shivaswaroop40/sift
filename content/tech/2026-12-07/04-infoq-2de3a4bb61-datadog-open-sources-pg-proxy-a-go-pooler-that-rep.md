---
id: 2de3a4bb61
title: Datadog open-sources PG Proxy, a Go pooler that replaces its PgBouncer, HAProxy and Envoy mix
original_title: Datadog Open-Sources PG Proxy to Unify PostgreSQL Pooling and Routing
url: >-
  https://www.infoq.com/news/2026/12/datadog-pg-proxy/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-07"
published_at: "2026-12-06T18:10:00.000Z"
authors:
  - Robert Krzaczyński
comments: null
tags:
  - postgresql
  - connection-pooling
  - pgbouncer
  - datadog
  - open-source
  - go
  - news
why_read: >-
  The original is short and lists the routing behaviour, the published scale figures and exactly
  which internal features Datadog left out, which helps you judge whether it could replace your
  PgBouncer setup.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Datadog has released PG Proxy, a PostgreSQL proxy and transaction-level connection pooler written in Go. It replaces a stack in which applications used direct connections, PgBouncer for pooling, HAProxy for load balancing and traffic shifting, and Envoy for discovery and health checks. Datadog says it runs in front of thousands of PostgreSQL hosts and hundreds of logical clusters.

The split stack meant separate configuration, metrics and scaling controls. Migrations were awkward because DNS, proxy settings and application endpoints all had to change together. With PG Proxy, destinations can change behind a stable proxy endpoint and database name. That is the practical gain for anyone who has run a cluster cutover through several layers.

Each instance can use multiple CPU cores, unlike PgBouncer's single-threaded process. Datadog reports over 600,000 open client connections, over 200 million authentications a day and about 4 trillion messages a month. Named prepared statements work under transaction pooling because the proxy tracks them per client and prepares them on whichever backend connection is assigned. These are Datadog's own figures.

Dynamic routing sends read-only transactions to replicas and keeps writes, locking reads and most function calls on the primary. Clients opt in per connection. There are limits. Internal load-shedding, Database Monitoring hooks and the JWT authentication system are not in the open-source release. Direct TLS with ALPN from libpq 17 is not handled today.
