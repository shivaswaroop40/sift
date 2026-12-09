---
id: caaf77dc11
title: Cloudflare raises R2 Standard storage price 23% to $0.0185 per GB, egress stays free
original_title: Cloudflare hikes R2 storage prices 23%, keeps egress free
url: >-
  https://www.theregister.com/saas/2026/12/09/cloudflare-hikes-r2-storage-prices-23-keeps-egress-free/5315545
source: The Register
kind: news
section: industry
date: "2026-12-09"
published_at: "2026-12-09T14:03:00.000Z"
authors:
  - Richard Speed
comments: null
tags:
  - cloudflare
  - r2
  - object-storage
  - pricing
  - egress
  - hardware-costs
  - news
why_read: >-
  The original has the exact dates and which R2 charges are unchanged, which you need to rework
  storage cost estimates before January.
rank: 7
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Cloudflare is raising R2 Standard storage from $0.015 to $0.0185 per GB per month, citing rising hardware costs. New or restarted pay-as-you-go subscriptions pay the higher rate from 1 January 2027. Existing pay-as-you-go subscribers follow in March. Contract rates hold until renewal.

Only Standard storage changes. Infrequent Access storage, Class A operations and Class B operations keep their current prices. Cloudflare also added options for reserved bandwidth over dedicated links in 100 Gbps increments, and higher limits on its shared network. Default upload and download limits stay at 100 Gbps each.

The new rate is still below AWS S3 Standard at $0.023 per GB per month for the first 50 TB in US East, though AWS pricing varies by region. For anyone modelling egress-heavy workloads, the gap is narrower but the free egress remains the main difference.

Cloudflare did not say prices might fall as hardware constraints ease, unlike Raspberry Pi in a similar rise. OVH has also begun raising dedicated server prices in the second half of 2026, which suggests the pressure is not limited to one vendor.
