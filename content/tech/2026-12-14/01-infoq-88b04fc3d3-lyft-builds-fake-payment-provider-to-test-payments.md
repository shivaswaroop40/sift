---
id: 88b04fc3d3
title: Lyft builds fake payment provider to test payments under production load
original_title: Lyft Extends Production Load Testing to Payment Services with Fake Provider
url: >-
  https://www.infoq.com/news/2026/12/lyft-fake-payment-provider/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-14"
published_at: "2026-12-14T14:41:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - load-testing
  - payments
  - failure-injection
  - simulation
  - production-testing
  - news
why_read: >-
  The original details the token-based scenario model, the provider interface design, and the limits
  of the fake compared with processor sandboxes.
rank: 1
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Lyft has built a fake payment provider that lets engineers include payment services in production load tests without processing real transactions. It implements Lyft's internal payment-provider interface, which abstracts external processors behind common operations including tokenization, authorization, capture, refund and void. It can simulate intermediate failures that processor test cards cannot, such as a successful authorization followed by a failed capture, a retry, or a refund failure.

The design avoids mimicking any processor's API. Because every processor response is already translated into one internal representation, the fake only has to produce outcomes the platform already understands, and the payment router invokes it without changes to services above the provider layer. Scenario behaviour persists across service boundaries through payment tokens, and scenarios support configurable delays, error codes, retry behaviour and probabilistic failures.

Access is restricted to simulated users through independent checks, and transactions are tagged separately from real payment activity. The work extends Lyft's simulated-rides platform, which previously bypassed payment processing, so simulated rides now flow through the entire stack. Engineers can use simulated riders as production canaries, selecting scenarios such as soft declines or delayed processor responses to validate retry and fallback paths before exposing changes to real customers.

Lyft reports the application tier and datastores scaled under production load, with autoscaling keeping pace, no DynamoDB throttling and healthy Aurora PostgreSQL connection pools. The fake does not replace processor sandboxes, as it does not exercise processor-specific request construction, response parsing or error mapping. Lyft plans to move the implementation from a library spread across repositories to a standalone service with an API for defining scenarios.
