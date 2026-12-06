---
id: 387a47925c
title: Cryptographers suspect P-256 is weaker than 128 bits, but no public paper shows how
original_title: Yes, P-256 is probably cooked
url: https://www.int08h.com/post/how-cooked-are-your-keys/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-06"
published_at: "2026-12-05T17:37:21.000Z"
authors:
  - int08h
comments: https://news.ycombinator.com/item?id=50775795
tags:
  - cryptography
  - p-256
  - post-quantum
  - tls
  - pki
  - openssh
  - community
why_read: >-
  You get a dated timeline of vendor and standards reactions to the P-256 rumours, plus a summary
  table of who is changing defaults and when.
rank: 1
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

An int08h blog post collects a week of hints that P-256 offers well under its expected 128 bits of security. No public paper describes an attack. The evidence is secondhand: an NSA advisory, a Bruce Schneier note citing an unnamed source that P-256 was "broken", and an anonymous source who also named Curve25519.

Responses are already concrete. Chrome plans to distrust P-256 CA keys on 15 March 2027. Let's Encrypt recommends P-384 and RSA-3072 as client defaults. OpenSSH now generates ECDSA on P-384 instead of Ed25519 by default. Other voices urge a faster move to ML-KEM and ML-DSA.

For anyone running PKI, TLS termination or signing infrastructure, the practical question is which keys and curves you depend on and how quickly you can rotate them. The author says the scope is unknown. Whether the attack needs only a public key, many signatures or a precomputed table would change the risk a great deal.

Treat the specifics with caution. The 2^64 to 2^85 operations estimate is described as conjectural, and the author admits there is no detail on what the attack is. The post is speculation about AI-assisted cryptanalysis, with the vendor reactions as the firmest facts.
