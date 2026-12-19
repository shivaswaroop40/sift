---
id: dae9183361
title: LinkedIn's Database Pin preserves consistency during live Oracle to MySQL migration
original_title: LinkedIn Uses Database PIN to Preserve Consistency During Live Database Migrations
url: >-
  https://www.infoq.com/news/2026/12/linkedin-database-pin-migration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-19"
published_at: "2026-12-18T14:16:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - databases
  - migration
  - consistency
  - replication
  - mysql
  - oracle
  - news
why_read: >-
  The original details the pin-store design, the five alternatives LinkedIn rejected, and the
  rollout steps it used to move business systems off Oracle.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

LinkedIn's Business Platform has introduced Database Pin, a per-entity routing mechanism that preserves read-after-write consistency during live database migrations. The team built it to move payments, billing, quoting, contracts and ordering from Oracle to MySQL without interrupting customer traffic. A pin is a short-lived key-value record. A routing library checks the pin store before every read and write, and an active pin overrides the migration feature flag. Writes refresh the pin, and its TTL covers replication lag.

The mechanism addresses a consistency risk in asynchronous replication. A write can succeed on one database while a later read reaches another before the change replicates, exposing stale financial data or inconsistent order states. LinkedIn evaluated five alternatives, including dual writes, CDC with shadow reads, distributed locking, cohort-based write blocking and dual reads with conflict resolution. Each carried trade-offs in consistency, availability or complexity. The implementation builds on LinkedIn's Entity Routing Service, which has used pinning for over a decade. Database Pin works without it in single-data-centre deployments.

The rollout starts with a snapshot of the source database and bidirectional replication. The team then enables Database Pin, validates the target through shadow reads and write tests, and raises the feature flag gradually while watching replication lag, latency and read mismatches. The migration is complete when the flag reaches 100 percent and no active pins reference Oracle. The pin store added no more than 10 milliseconds of p90 latency on Couchbase.

Strict mode rejects a write if the pin cannot be persisted first. Lenient mode favours availability. The default is fail-open, so a pin-store outage falls back to feature-flag routing and can expose recently migrated entities to stale reads. LinkedIn says the pattern suits systems with stable entity identifiers, consistent pin visibility across data centres, bounded replication lag and tolerance for an extra write-path dependency. Migrations that tolerate downtime or don't need per-entity routing may find simpler approaches sufficient.
