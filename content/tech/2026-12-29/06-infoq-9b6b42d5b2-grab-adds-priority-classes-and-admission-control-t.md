---
id: 9b6b42d5b2
title: Grab adds priority classes and admission control to contain merchant data failures
original_title: Grab Redesigns Shared Merchant Data Service to Contain Cascading Failures
url: >-
  https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-29"
published_at: "2026-12-28T14:08:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - grab
  - redis
  - caching
  - resilience
  - admission-control
  - cascading-failures
  - news
why_read: >-
  The original post details the failure sequence, the admission control design, and load test
  results comparing database CPU with and without the limiter.
rank: 6
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Grab has redesigned its shared Merchant Data Service (MDS) after unstable Redis caused cascading failures. Cache reads timed out and fell back to the database, and retries added load to an already degraded system. The redesign introduces three request classes, a token-budget admission controller for database fallback, per-class Redis connection pools and circuit breakers, and centrally managed runtime traffic controls.

The failure loop will be familiar to anyone running a cache-aside service. Cache errors followed the same path as cache misses, fallback traffic had no admission limits, and all workloads competed for the same connections regardless of priority. Grab's fix treats fallback as bounded work rather than a safety net, which is the transferable lesson for shared read services.

P0 covers interactive reads, P1 routine production reads, and P2 deferrable background work. Unclassified clients default to P2 and are rejected during cache failures. Operators can throttle specific clients, endpoints, or whole priority classes without a deploy. In load tests, admission control rejected excess fallback requests before they reached the database, keeping work within budget and lowering average database CPU under heavy load.

The MDS SDK adds an opt-in cache for approved read paths, letting applications serve previously observed values within configured freshness windows when fresh data is unavailable. Future work includes coordinating admission decisions across service layers, end-to-end retry budgets, and propagating server-validated request priorities to downstream dependencies.
