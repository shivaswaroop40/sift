---
id: 539c2015fe
title: Meta moved ads ranking streaming state from ZippyDB to local RocksDB
original_title: "From Batch to Streaming: Reusing a Migration Methodology at Meta Scale"
url: >-
  https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/
source: Meta Engineering
kind: blog
section: systems
date: "2026-12-14"
published_at: "2026-12-14T16:59:59.000Z"
authors: []
comments: null
tags:
  - meta
  - streaming
  - rocksdb
  - migration
  - state-management
  - blog
why_read: >-
  It explains how the shadow, reverse-shadow and cleanup phases were adapted for pipelines that
  never stop, and how correctness was judged without exact matches.
rank: 8
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Meta describes migrating the hundreds of live streaming pipelines behind ads ranking off ZippyDB, its distributed key-value database, onto local disk running RocksDB with periodic backups to cloud storage. If a machine fails, a pipeline restores from its most recent backup. The pipelines run on XStream, Meta's stream processing platform. The old design made a network request for every lookup and update, and reserved per-shard capacity for peak load whether or not it was used. Stream workloads read and update the same keys repeatedly, so that overhead added up.

The migration reused the methodology from Meta's earlier data ingestion migration. Every pipeline passed through shadow, reverse shadow, and cleanup phases, advancing only after its output matched the old system exactly, with no slowdown and no extra resource use, for several days in a row. The original kept running until cleanup, so rolling back needed no rebuilding. The only irreversible step, retiring the original, came after the new pipeline had served real traffic cleanly for a week on its own.

Streaming broke the batch playbook in five ways. A pipeline never stops, so there is no natural moment to compare results. Two live pipelines are a few seconds apart, so their latest results differ even when both are correct. New pipelines need warm-up time; one counting a week of activity is not useful until it has seen a week of data. Status shows a pipeline is running, not that its output is correct. And XStream runs several pipeline kinds, so each step needed per-kind rules.
