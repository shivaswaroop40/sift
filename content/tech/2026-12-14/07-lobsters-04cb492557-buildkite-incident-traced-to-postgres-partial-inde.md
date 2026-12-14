---
id: 04cb492557
title: Buildkite incident traced to Postgres partial index and a one-row estimate
original_title: Analyzing the Buildkite incident on Nov 11, 2026
url: https://surfingcomplexity.blog/2026/12/13/buildkite-incident-nov-11-2026/
source: Lobsters
kind: community
section: infrastructure
date: "2026-12-14"
published_at: "2026-12-14T08:23:27.000Z"
authors:
  - surfingcomplexity.blog via typesanitizer
  - surfingcomplexity.blog via typesanitizer
comments: https://lobste.rs/s/b8yhoi/analyzing_buildkite_incident_on_nov_11
tags:
  - postgres
  - query-planner
  - incident-analysis
  - ci
  - partial-indexes
  - community
why_read: >-
  The original reconstructs the schema, the skip-build flow, and the planner mechanics that turned a
  one-row estimate into slow queries.
rank: 7
interest_score: 6.3
depth_score: 7
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

On 11 November 2026 at 18:25 UTC, a Buildkite customer with several thousand builds in the scheduled state enabled the option to skip queued intermediate builds. A worker then ran UPDATE statements marking each scheduled build as skipped, matching on both primary key and current state. The table carries a partial index covering only rows in the 'scheduled' state. Postgres statistics estimated a single scheduled row, so the planner chose that partial index over the primary key, and the skip queries ran slowly.

The failure mode is not specific to Buildkite. Hochstein suspects the state match guards against concurrency, so a job another worker has started is never marked skipped. Postgres estimates row counts from periodic random samples, and a rare state can go entirely unsampled, collapsing the estimate to one row. When both candidate plans estimate one row, the planner picks the partial index. The real count was several thousand.

Hochstein's account is partly inference. Buildkite's writeup does not publish the schema or exact SQL, so he reconstructs the update statement and worker flow from context. He also expects more incidents like this. As LLMs push up the volume of code changes and organisations move away from human review, CI systems become the bottleneck for getting code into production, whether in-house or external.
