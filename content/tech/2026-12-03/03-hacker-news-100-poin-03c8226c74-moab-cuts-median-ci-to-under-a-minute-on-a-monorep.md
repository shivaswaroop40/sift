---
id: 03c8226c74
title: Moab cuts median CI to under a minute on a monorepo with millions of lines of code
original_title: Subminute CI
url: https://engineering.moab.com/posts/subminute-ci/
source: Hacker News (100+ points)
kind: community
section: infrastructure
date: "2026-12-03"
published_at: "2026-12-02T17:54:06.000Z"
authors:
  - tamentis
comments: https://news.ycombinator.com/item?id=50732761
tags:
  - ci
  - monorepo
  - pytest
  - test-performance
  - caching
  - postgres
  - community
why_read: >-
  The original gives a concrete checklist of changes at each layer, from fork-based test execution
  to disk caching, with the trade-offs the team chose, though it offers no per-change timing
  breakdown.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Moab, which sells ERP software for equipment businesses, says it moved to a monorepo over one weekend in August and brought median CI time under 1 minute. It has held that while adding tests. A run with its original pytest and xdist setup on GitHub Actions timed out after 3 hours.

The post groups the work into parallelism, caching, hardware and elimination. The app is initialised once, frozen and forked per vCPU. Tests are spread across runners by past timings, then across processes with a Longest Processing Time heuristic. Untimed tests are hash partitioned. Every check runs as its own job.

Caching relies on a persistent disk on each runner. It holds a git mirror, Docker images and warmed pages. A Postgres snapshot in S3 skips schema construction and fixture loading, with migrations applied only when a PR has them. Runners are 16 vCPU machines from a vendor, starting in 8 to 12 seconds. Two 16 vCPU machines started faster than one 32 vCPU machine.

The elimination list is long. It includes lazy imports, skipped garbage collection during import, deferred Pydantic and Flask route setup, flush instead of commit in FactoryBoy, squashed migrations and faster tooling such as uv and ruff. They also replaced xdist with native forking. They run every unit test on every PR and chose not to select tests by change, because correctness matters more than the speed gain.
