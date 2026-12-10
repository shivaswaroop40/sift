---
id: a5c1c7479f
title: PlanetScale will hold Postgres 19 back until 19.1 after a dozen bugs in six days
original_title: What's the rush? Postgres 19.0 at PlanetScale
url: https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale
source: Lobsters
kind: community
section: systems
date: "2026-12-10"
published_at: "2026-12-10T15:31:49.000Z"
authors:
  - planetscale.com via eatonphil
  - planetscale.com via eatonphil
comments: https://lobste.rs/s/ms6c9d/what_s_rush_postgres_19_0_at_planetscale
tags:
  - postgres
  - postgres-19
  - planetscale
  - database-upgrades
  - release-management
  - pg-upgrade
  - community
why_read: >-
  You get a concrete list of 19.0 bugs, the git-history method behind the 'wait for .1' advice, and
  upgrade notes on collation rebuilds and REPACK locking.
rank: 12
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

PlanetScale has made Postgres 19.0, released on 19 November 2026, available only as a preview. It will wait for 19.1, expected in Q1 2027, and run it through its validation process before general availability. More than a dozen bugs were reported in the first six days, including a backend crash with auto_explain.log_analyze, a pg_upgrade failure from 18, and a planner regression slowing planning by up to 4x.

The company argues that a managed database raises the stakes. pg_upgrade has no downgrade path, so a customer hit by a 19.0 bug can wait for a fix, carry a patch, or move data back to 18. It also has to rebuild and test its own and community extensions, and validate the new version through Neki's routers, control plane and failover.

The 19 cycle was unusually messy. The project closed 208 open items before GA, against 59 for version 18. It needed four betas and two release candidates, and GA slipped 55 days later than 18. Beta 4 removed several features, including SQL/PGQ graph queries and online data checksums. Robert Haas attributes much of the fix volume to LLM-assisted bug finding.

PlanetScale also counted version-specific fixes in the git history for Postgres 13 to 17. Fixes ran at about twice the later rate before the first minor release. Serious .0 bugs sometimes lingered, such as silently missed rows in concurrent index builds in 14.0 to 14.3. This is one vendor's analysis, and it has a commercial reason to favour caution.
