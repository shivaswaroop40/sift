---
id: fbd9868179
title: Chrome will distrust ECDSA P-256 CA keys from March 2027 amid undisclosed cryptography warnings
original_title: Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings
url: >-
  https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/
source: BleepingComputer
kind: news
section: policy
date: "2026-12-05"
published_at: "2026-12-04T18:09:49.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - chrome
  - ecdsa
  - p-256
  - post-quantum
  - pki
  - certificate-authorities
  - news
why_read: >-
  The article gives the Chrome deadline, the sites already using P-256 CA keys, and the official
  statements on the undisclosed discovery, with clear notes on what remains unconfirmed.
rank: 6
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Google says Chrome will stop trusting certificate authority keys that use ECDSA P-256 (secp256r1) from 15 March 2027. After that date, users visiting sites with affected certificate chains will see a full-page security warning. Google has contacted the affected CAs and tells site operators to get replacement certificates before the deadline.

BleepingComputer found P-256 CA keys in the chains of many prominent sites, including Google, Cloudflare, OpenAI, Anthropic's API and the FBI. If you run TLS endpoints, check which intermediate and root keys sit in your chains and ask your CA or host about replacements.

Google also urges operators to replace their own P-256 server keys and adopt hybrid ML-KEM key agreement. It plans to work with CAs on Merkle Tree Certificates early next year, to allow post-quantum authentication.

The context is unclear. The NSA, and the UK's NCSC, said AI companies reported a discovery affecting cryptography in use, without naming algorithms. US agencies say there is no immediate widespread threat. Bruce Schneier cites a source saying P-256 was broken, but does not know the details. Whether Google's move is linked is unconfirmed.
