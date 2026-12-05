---
id: 0cc57268de
title: Google sets March 2027 deadline for Chrome to distrust P-256 CA keys; Mozilla also moves away
original_title: Google, Mozilla kicking out P-256 in wake of mystery cryptographic algo weakness
url: >-
  https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707
source: The Register
kind: news
section: security
date: "2026-12-05"
published_at: "2026-12-04T17:02:00.000Z"
authors:
  - Connor Jones
comments: null
tags:
  - p-256
  - tls
  - chrome
  - mozilla
  - post-quantum
  - web-pki
  - news
why_read: >-
  The article gives the exact Chrome deadline, the recommended replacement algorithms and what
  Mozilla has and has not said, which helps with scoping a certificate audit.
rank: 5
interest_score: 7.3
depth_score: 5
novelty_score: 9
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Google says that from 15 March 2027 Chrome will stop trusting certificate chains whose root or intermediate CA keys use P-256. Sites that miss the date will show a full-page TLS warning. Google advises operators to get CNSA 1.0-compliant certificates from their CA, meaning P-384, RSA-3072 or stronger, and to enable hybrid key exchange such as X25519MLKEM768.

Mozilla is also moving off P-256 in TLS key shares and Web PKI, but with no hard deadline. It says it has not been told what the recent cryptanalytic discoveries are. It assumes at least one widely deployed asymmetric cryptosystem could be within reach of well-resourced state actors. Some Firefox components still use P-256, Curve25519 and RSA-2048, and Mozilla has not decided whether to harden classical algorithms first or go straight to post-quantum.

Neither company has explicitly linked its move to the weakness disclosed by intelligence agencies this week. Google did not respond to The Register on the point. The joint US agency statement says the advances pose no immediate, widespread threat. The nature of the weakness is unknown, and the article says it may never be published.

For anyone running TLS infrastructure, the practical work is an audit of which certificates and chains use P-256 and what your CA plans to do about it. An advisor quoted in the piece says to engage the CA now rather than in February. Mozilla enabled post-quantum TLS certificates last month, but with no publicly trusted post-quantum CAs they only work for private deployments.
