---
id: 98ff1caf17
title: CloudFront hit 122 Tbps during the GTA VI launch, 4.1x its normal peak
original_title: Amazon CloudFront Saw a 4x Traffic Surge During GTA VI Launch
url: >-
  https://www.infoq.com/news/2026/12/cloudfront-gta-vi-launch/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-13"
published_at: "2026-12-13T06:31:00.000Z"
authors:
  - Renato Losio
comments: null
tags:
  - cdn
  - cloudfront
  - caching
  - aws
  - game-downloads
  - news
why_read: >-
  The original gives AWS's full architecture breakdown, the RIPE NCC multi-CDN measurements and the
  cost arithmetic behind a 122 Tbps peak.
rank: 12
interest_score: 5
depth_score: 5
novelty_score: 6
utility_score: 4
scored: true
model: glm-5.3
---

AWS says CloudFront carried a large share of the 200+ GB Grand Theft Auto VI download, peaking at 122 Tbps of game downloads plus Twitch and Amazon IVS video traffic. Download traffic hit 4.1 times its normal daily maximum. Cache hit ratios reached 98.4% at edge locations and 99.5% inside ISP networks. The launch rolled west from Auckland over 18 hours.

The peak was absorbed by more than 750 edge locations and over 1,550 points of presence embedded in ISP networks. Those embedded POPs served traffic from inside local networks, cutting reliance on external links and ISP backbones. They recorded an 18% lower median time to first byte at normal error rates, which adds up across a 200 GB download split into thousands of chunks. AWS credits distributed caching, request consolidation and Origin Shield, with no pre-warming.

For similar launches, AWS recommends a multi-tier cache hierarchy rather than pre-warming, splitting large files into cacheable chunks, and choosing origins by content type and geographic proximity. Edge authorisation matters too. Signed URLs, signed cookies or token validation in CloudFront Functions let the edge check each request before serving bytes, with no extra round trip to the origin.

The figures come from AWS's own reporting, and CloudFront was not alone. A RIPE NCC study using more than 15,000 Atlas probes found Akamai, Fastly, Google Cloud and G-Core also serving console downloads, and surprisingly few on-net caches. Diego Marques puts 122 Tbps at roughly 55 PB an hour, about $2.7M per hour at list egress pricing, though nobody pays list at that scale. DE-CIX, Virgin Media O2 and Comcast all reported record traffic.
