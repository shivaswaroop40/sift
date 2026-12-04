---
id: add45323b4
title: Meta reports AI-assisted distinguishers against reduced-round AEGIS-128L, full cipher unaffected
original_title: Using AI to Expand the Cryptanalytic Frontiers of AEGIS-128L
url: >-
  https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/
source: Meta Engineering
kind: blog
section: papers
date: "2026-12-04"
published_at: "2026-12-02T18:00:15.000Z"
authors: []
comments: null
tags:
  - cryptography
  - aegis-128l
  - cryptanalysis
  - ai-research
  - libaegis
  - meta
  - blog
why_read: >-
  You get the claimed attack parameters and the structure of the multi-model cross-checking setup,
  including the null-control step, though the source text cuts off partway through the campaigns.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Meta researchers used several AI models to attack deliberately weakened versions of AEGIS-128L, an AES-round-based authenticated cipher. On the output an attacker observes, they report a distinguisher reaching four of 10 rounds with 2^16 queries. The best published result reached two rounds with 2^128. On internal state, they match the six-round reach with 2^96 times less data.

Both results rest on one observation: where the attacker varies the input matters, not only how much. The full 10-round cipher showed no finding. All results assume an adversary who chooses the nonce, which real deployments do not allow. Meta says there is no reason to stop using AEGIS-128L.

The method is the more interesting part. One model proposed ideas, another was rewarded for refuting them, and independent clean-room reviews rebuilt key results. The first campaign was a null control: 17 standard attacks on full AEGIS-128L, which found nothing. Meta argues this gives credibility to later positive claims.

The work also flagged that libaegis does not erase its internal state after use. That matters only if an attacker can already read process memory, and it does not expose the key. Maintainers see clearing as the caller's job, so Meta sent a patch that clears it inside the library. The post is truncated before the later campaigns.
