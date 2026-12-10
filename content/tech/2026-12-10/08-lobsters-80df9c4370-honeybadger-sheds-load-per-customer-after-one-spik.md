---
id: 80df9c4370
title: Honeybadger sheds load per customer after one spike failed 1 in 7 reports
original_title: "Load shedding: how we protect ingestion from one customer"
url: https://www.honeybadger.io/blog/load-shedding/
source: Lobsters
kind: community
section: infrastructure
date: "2026-12-10"
published_at: "2026-12-10T18:17:03.000Z"
authors:
  - honeybadger.io by kevinwebster
  - honeybadger.io by kevinwebster
comments: https://lobste.rs/s/nd3xs1/load_shedding_how_we_protect_ingestion
tags:
  - load-shedding
  - ingestion
  - autoscaling
  - go
  - reliability
  - multi-tenancy
  - community
why_read: >-
  The original has interactive simulations comparing no shedding, random shedding and per-customer
  shedding, plus the implementation detail the excerpt cuts off before reaching.
rank: 8
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Honeybadger's Go ingestion service, the collector, was overwhelmed in July 2026 when one customer went from almost zero errors to about four times normal total traffic within minutes. Everyone else saw roughly 1 in 7 error reports fail. Earlier floods of oversized payloads had also saturated CPU while request counts barely moved.

Autoscaling on CPU, request count, errors or latency each failed. CPU pins at 100% and does not say how much capacity is needed. Load balancer counts miss requests it rejects itself. Errors and latency move too late. New servers also take a minute or more to arrive.

The team dropped rate limiting as the wrong tool, since it sets what a customer may send, not what the collector can take. Past capacity, the collector finished fewer requests, and it kept working up to 30 seconds on requests whose clients had gone. Random CPU-based shedding fixed the collapse but made every customer lose the same share.

Their approach sheds only the customer most likely causing the spike, using each customer's request count from the previous minute, and lets them back in once CPU recovers. Other firms rank traffic by importance, which does not suit them because all customer data matters equally. The excerpt cuts off before the implementation details.
