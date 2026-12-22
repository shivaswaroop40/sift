---
id: 78e98d6c48
title: Cloudflare rate limiting now counts requests globally across all data centres
original_title: Introducing global rate limiting
url: https://blog.cloudflare.com/global-rate-limiting/
source: Cloudflare Blog
kind: blog
section: infrastructure
date: "2026-12-22"
published_at: "2026-12-21T14:00:00.000Z"
authors:
  - Andrew Jeffery
comments: null
tags:
  - rate-limiting
  - cloudflare
  - waf
  - edge
  - distributed-counters
  - blog
why_read: >-
  The original explains the replication design behind the global counters and how fallback
  enforcement works when coordination lags.
rank: 9
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare has launched global rate limiting, now in early access under its Advanced Rate Limiting product. Previously, WAF rate limiting rules were enforced per data centre. A rule allowing 10 requests per 10 seconds could pass six requests in San Francisco and six in London, sending 12 to the origin while each local count stayed under the threshold. Global rules now combine counters from all 340-plus data centres into one total that every location enforces.

This matters most for rules that count on API keys, headers or session IDs rather than IP addresses. Such traffic can arrive at data centres anywhere in the world, and customers previously had to guess a per-location limit that approximated real origin capacity. IP-based rules keep local counters, since IP routing is geographically stable and typically hits the same data centre over minute-scale windows.

Counting is asynchronous. Each data centre evaluates traffic against the latest replicated global totals rather than waiting on a cross-region round trip, so counts can lag during sharp spikes and some extra requests pass before every location sees the threshold crossed. As a backstop, each data centre also enforces against its own local count, and if global coordination is delayed or unavailable, rules fall back to per-data-centre enforcement. Protection is never weaker than without global counting.

To use it, tick the Use global rate limiting checkbox when creating or editing a rule, or drop cf.colo.id from the characteristics field via the API. It works with all characteristics except ip.src and cf.unique_visitor_id. It is available in early access to Advanced Rate Limiting customers through their account team.
