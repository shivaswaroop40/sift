---
id: afa7cee536
title: Genuine L[1/2] subexponential algorithm claimed for elliptic curve discrete logs
original_title: Subexponential L[1/2, sqrt(12)] Elliptic Curve Discrete Logarithms
url: https://hexagonmath.org/pdf/2612.02490v1
source: Lobsters
kind: community
section: papers
date: "2026-12-17"
published_at: "2026-12-16T12:11:31.000Z"
authors:
  - hexagonmath.org via nk_kolja
  - hexagonmath.org via nk_kolja
comments: https://lobste.rs/s/e4plbx/subexponential_l_1_2_sqrt_12_elliptic
tags:
  - cryptography
  - elliptic-curves
  - discrete-logarithm
  - secp256k1
  - algorithms
  - community
why_read: >-
  The paper sets out the deterministic construction behind the L[1/2] bound and the endomorphism
  argument that leaves secp256k1 weaker than P-256 and Ed25519.
rank: 9
interest_score: 6.7
depth_score: 8
novelty_score: 8
utility_score: 4
scored: true
model: glm-5.3
---

A paper claims an algorithm for the elliptic curve discrete logarithm problem with complexity L[1/2, √12]. A previous algorithm described as subexponential was barely below exponential. This one is a genuine L[1/2] result. The constants are galactic, so the asymptotic gain only shows up at sizes far beyond real keys. The algorithm is also claimed to be deterministic, which leaves randomisation and heuristics as possible routes to speedups.

The discrete logarithm problem is the hardness assumption behind elliptic curve cryptography, so a true subexponential bound matters for long-lived keys even when the constants make it impractical today. Curve structure changes the picture. secp256k1 has additional endomorphisms, which improve the attack to L[1/2, √6]. It is therefore weaker under this algorithm than P-256 and Ed25519.

Nothing deployed is affected at current key sizes, and this is one paper's claim rather than a verified result. The detail worth tracking is the deterministic construction. If randomised variants shrink the constants, the asymptotic gain starts to matter for key sizes in real use.
