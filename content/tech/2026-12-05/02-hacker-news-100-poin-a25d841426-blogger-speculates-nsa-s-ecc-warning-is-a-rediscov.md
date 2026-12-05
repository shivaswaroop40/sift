---
id: a25d841426
title: Blogger speculates NSA's ECC warning is a rediscovery of a weakness known since 2015
original_title: Did AI rediscover a cryptographic attack NSA had known since 2015?
url: https://an.dywa.ng/ecc.html
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-05"
published_at: "2026-12-04T16:00:11.000Z"
authors:
  - cbeuw
comments: https://news.ycombinator.com/item?id=50762585
tags:
  - cryptography
  - ecc
  - nsa
  - post-quantum
  - curve25519
  - speculation
  - community
why_read: >-
  You get a timeline of NSA guidance on curves, RSA and hybrid PQC that you can check against your
  own view of the theory.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

An author on an.dywa.ng argues that the NSA's announcement of "recent discoveries" affecting elliptic curve cryptography is a rediscovery, not a new finding. The post says the NSA may have known of an expensive but feasible attack on 256-bit curves since 2015, and that LLMs reproducing it forced disclosure. This is speculation, not evidence.

The case rests on circumstantial points. CNSA 1.0 in 2015 required P-384 for elliptic curves but allowed 3072-bit RSA and DH. P-256 dropped out of Suite B. A 2017 NIST plan to standardise Curve25519 did not happen. The NSA also told vendors not to move from RSA to ECC, and it opposed hybrid ECC and PQC schemes at the IETF.

The author reasons that the NSA is confident the attack will not scale to 384-bit curves, which is why those remain approved. The post also claims LLMs now make cryptanalysis secrets hard to keep, so NSA statements about what it has not found deserve some trust. These are the author's beliefs and are not sourced in the excerpt.
