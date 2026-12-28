---
id: 6cd9804a05
title: Uber's Muttloader runs 2,000 production failover tests a month on nearly 500 services
original_title: Uber Automates Production Failover Testing to Strengthen Service Resilience
url: >-
  https://www.infoq.com/news/2026/12/uber-failover-testing/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-28"
published_at: "2026-12-28T12:00:00.000Z"
authors:
  - Craig Risi
comments: null
tags:
  - uber
  - failover-testing
  - load-testing
  - service-mesh
  - resilience
  - autoscaling
  - news
why_read: >-
  The original details Muttloader's PID-based traffic shifting, safety controls and eligibility
  checks, plus the 2020 incident that motivated it.
rank: 6
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Uber's internal platform Muttloader automates failover testing against live production traffic. It uses the Muttley service mesh load balancer to redirect requests away from chosen service instances, concentrating load on those that remain. A PID controller ramps traffic to a target, typically CPU utilisation, and holds it there for a configurable period. A health monitor watches hundreds of signals and aborts the test when degradation appears. Uber reports roughly 2,000 tests a month across nearly 500 services.

The motivation was an October 2020 incident. A database cluster tracking Uber Eats delivery orders failed in one region, and engineers moved traffic elsewhere. The remaining infrastructure could not absorb the extra demand, so the mitigation caused a second outage and left roughly half of delivery orders unassigned for hours. Company-wide drills were costly, risky and impractical at peak times, and staging could not reproduce production traffic patterns, dependencies and cache behaviour.

The tests have caught real problems. In late 2025 they identified 39 critical services that could not have handled predicted failover demand over the holidays, and covered services avoided capacity overload during a major 2026 outage. Results feed Uber's centralised autoscaling system, and Uber attributes tens of millions of dollars in compute savings and more than 125,000 returned CPU cores since 2025 to related optimisations. Limits remain. Stateful services resist traffic redistribution, and noisy alerts, hardware differences and service dependencies complicate execution.
