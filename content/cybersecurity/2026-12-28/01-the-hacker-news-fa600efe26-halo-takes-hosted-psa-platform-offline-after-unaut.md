---
id: fa600efe26
title: Halo takes hosted PSA platform offline after unauthenticated RCE exploit goes public
original_title: Halo Takes Its Entire Hosted PSA Platform Offline After a No-Login Exploit for HaloPSA Goes Public
url: https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-28"
published_at: "2026-12-28T03:49:24.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - halopsa
  - unauthenticated-rce
  - msp
  - proof-of-concept
  - exploit
  - news
why_read: >-
  You will get the researcher's account of the unauthenticated HaloPSA exploit chain and how Halo
  responded.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Halo has taken its entire hosted PSA platform offline after an exploit chain for HaloPSA was published. The chain includes working proof-of-concept code and lets attackers run code on HaloPSA servers without signing in. The researcher who developed it and the security companies that reviewed his code both confirm it works.

HaloPSA is the platform that managed service providers and IT teams use for support tickets, billing, and client work. A flaw that lets attackers run code without signing in needs no stolen credentials. The published proof-of-concept means exploitation takes little effort. Because MSPs run client operations through the platform, a single compromise could expose work across many client environments.
