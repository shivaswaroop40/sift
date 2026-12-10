---
id: a3ce2506ae
title: Cloudflare will stop serving 1.1.1.1 in Belgium from 2 January 2027 after court order
original_title: Cloudflare's forced withdrawal of 1.1.1.1 from Belgium
url: https://blog.cloudflare.com/1111-withdrawal-from-belgium/
source: Hacker News (100+ points)
kind: community
section: infrastructure
date: "2026-12-10"
published_at: "2026-12-10T10:10:33.000Z"
authors:
  - janee
comments: https://news.ycombinator.com/item?id=50836021
tags:
  - dns
  - cloudflare
  - belgium
  - censorship
  - court-order
  - infrastructure
  - community
why_read: >-
  The post explains Cloudflare's reasoning, the legal timeline, and how to check whether your own
  devices and DNS forwarders depend on 1.1.1.1 before the cutoff.
rank: 7
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Cloudflare says that from 2 January 2027 its public DNS resolver 1.1.1.1 will return DNS errors to clients geolocated to Belgium. The cause is an order from the French-speaking Commercial Court of Brussels, sought by DAZN and The 12th Player. It requires Cloudflare, Google and Cisco to block allegedly infringing sites via their public resolvers, with penalties of €100,000 per day.

Cloudflare says the order was issued ex parte in March 2025 and it learned of it weeks later. It has appealed, but fines are due to start in January before the appeal is heard. It argues that country-specific blocking would mean rearchitecting an unfiltered resolver, which it calls unworkable. Quad9 left France for similar reasons.

The practical risk is silent failure. Cloudflare says 1.1.1.1 does not know who its users are, so it cannot warn them. Its network data shows use by home users, hospitals, banks, rail and energy operators and EU institutions. Sites and apps will simply stop loading, probably without a clear cause.

Hardcoded resolvers are the sharpest problem. Routers, thermostats and sensors may ship with 1.1.1.1 fixed, and some owners cannot change it. Cloudflare says that after Quad9 left France such devices stopped resolving names, and some may need replacing if no firmware update exists.
