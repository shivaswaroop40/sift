---
id: 3620baf076
title: Honeycomb ingest outage followed a series of load optimisations that made the service more brittle
original_title: "Incident Report: Ingestion Outage"
url: https://www.honeycomb.io/blog/incident-report-ingestion-outage
source: Lobsters
kind: community
section: infrastructure
date: "2026-12-08"
published_at: "2026-12-08T13:53:19.000Z"
authors:
  - honeycomb.io via polywolf
  - honeycomb.io via polywolf
comments: https://lobste.rs/s/trcolx/incident_report_ingestion_outage
tags:
  - incident-report
  - honeycomb
  - kafka
  - load-shedding
  - observability
  - reliability
  - community
why_read: >-
  You get a detailed post-incident account of how performance tuning eroded headroom, and how an
  overnight on-call judgement call played out, from a team that runs high-volume ingest.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Honeycomb's US ingest service suffered 42 minutes of severe degradation and then 10 minutes of full unavailability on 25 November 2026. Rejected data that was not retried successfully was lost. Querying, the UI and the EU region were unaffected. The suspected trigger was a feature-flagged change to Kafka producer buffering and memory allocation.

Processing delays compounded, automated load shedding began refusing traffic, and failures cut cluster capacity so far that the only option was to turn off ingest at the load balancer. After 10 minutes it was re-enabled and stayed stable. A similar blip had appeared overnight and self-recovered, and an engineer had judged it low risk after about 70 minutes of investigation.

The investigation concluded that the Kafka change was one of many optimisations. Together they raised the baseline load each ingest instance carried in the short window before scaling out. That made the service more brittle, which the team says ran against their expectations. The changes had passed high-load soak and failure recovery tests.

The excerpt is truncated, so the full timeline, technical lineage and remediation details are not covered here. Honeycomb says it paused planned ingest and query work, and will prioritise overload management, change incident response practices and reassess how it prioritises reliability work.
