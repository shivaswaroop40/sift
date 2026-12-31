---
id: 414ad6b3d6
title: US agencies name DSA, deprecated Diffie-Hellman and pairing-based crypto as most at risk
original_title: US Government Names Crypto Algorithms at Risk From AI Discoveries
url: https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/
source: SecurityWeek
kind: news
section: policy
date: "2026-12-31"
published_at: "2026-12-31T08:33:19.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - post-quantum-cryptography
  - nist
  - elliptic-curves
  - diffie-hellman
  - ai-research
  - news
why_read: The original sets out which algorithms to replace first and the revised NIST deprecation dates.
rank: 8
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Five US agencies have told organisations which cryptographic systems to replace first after disclosures from OpenAI and Anthropic. The NSA, CISA, NIST, ONCD and ODNI issued a joint statement on Wednesday, following up a December 2 warning. The companies had confirmed that researchers working with unreleased AI models independently found weaknesses in the mathematics behind some cryptographic systems. The agencies consider DSA, deprecated Diffie-Hellman groups and elliptic curve pairing-based cryptography the most vulnerable, and recommend immediate mitigation.

The agencies also want faster migration away from prime-field elliptic curves other than P-384 and P-521, including P-256 and Ed25519. Officials said attacks on the three most vulnerable categories would need comparatively few resources, while attacks on the other curves would be significantly more resource-intensive. Matthew Green noted that pairing-based cryptography is used by Ethereum and Zcash, and that DSA and deprecated Diffie-Hellman groups may linger in IPsec VPNs, some TLS connections and older devices.

NIST has revised its cryptographic transition schedule. Elliptic curve cryptography on curves smaller than 384 bits is deprecated immediately and prohibited from 2028 except for certain legacy operations. RSA and larger curves including P-384 are deprecated at the start of 2029, and quantum-vulnerable public-key cryptography should be largely phased out by the end of 2032. Organisations that cannot move straight to PQC can use classical algorithms NIST still approves as an interim measure.

The underlying research cannot be independently verified. OpenAI and Anthropic have restricted access to their findings and withheld details of their methods. Both companies say the discoveries pose no immediate threat to the public, and each has brought its own PQC migration deadline forward to the first half of 2027.
