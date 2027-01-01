---
id: 1d18b066a6
title: NSA and NIST name the crypto algorithms AI threatens, with P-256 disallowed after 2027
original_title: NSA names the crypto algos AI has weakened, ruins NYE plans everywhere
url: >-
  https://www.theregister.com/security/2026/12/31/nsa-names-the-crypto-algos-ai-has-weakened-ruins-nye-plans-everywhere/5318764
source: The Register
kind: news
section: security
date: "2027-01-01"
published_at: "2026-12-31T17:17:01.000Z"
authors:
  - Brandon Vigliarolo
comments: null
tags:
  - nsa
  - nist
  - cryptography
  - post-quantum
  - elliptic-curve
  - ai
  - news
why_read: >-
  The original lists the exact algorithms and cutoff dates, so you can map your certificate estate
  against the 2027 and 2028 deadlines.
rank: 3
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

On December 30 the NSA, CISA, NIST, the Office of the Director of National Intelligence and the Office of the National Cyber Director named four categories of cryptography they say AI advancements threaten. They are the Digital Signature Algorithm, deprecated Diffie-Hellman groups including IKE groups 22, 23 and 24, elliptic curve pairing-based cryptography, and prime field elliptic curves other than P-384 and P-521. The agencies want them replaced with post-quantum cryptography on an accelerated timeline.

NIST has deprecated elliptic curve cryptography on curves smaller than 384 bits, including the widely used P-256, and recommends migrating off them now. Those curves will be disallowed after December 31, 2027, with limited exceptions for legacy uses. RSA and ECC on P-384 and larger curves are slated for deprecation after December 31, 2028, and all quantum-vulnerable public-key algorithms are planned to be generally disallowed after December 31, 2032.

The NSA rates DSA, the deprecated Diffie-Hellman groups and pairing-based cryptography as the most vulnerable, and says organisations should mitigate those risks immediately. The scale is large. Chris Hickman, chief security officer at Keyfactor, says his research has identified more than 10 billion digital certificates using the affected elliptic curve algorithms, before counting consumer devices and passkeys. His advice for businesses is to find where the affected cryptography runs, work out which systems depend on it, and plan replacement without disrupting operations.
