---
id: 4561b3012c
title: Anthropic's AI-found quantum attack on lattice crypto is not a practical threat, experts say
original_title: Amid Encryption Rumors, Anthropic Reveals AI-Found Attack on PQC
url: https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc/
source: SecurityWeek
kind: news
section: papers
date: "2026-12-01"
published_at: "2026-12-01T13:17:08.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - post-quantum-cryptography
  - ml-kem
  - ml-dsa
  - lattice-cryptography
  - anthropic
  - nist
  - news
why_read: >-
  Read it for the cryptographers' verdict on the attack's cost and their concrete migration advice,
  which separates the PQC risk from the RSA rumours.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Anthropic published four papers on lattice mathematics, produced by an internal research Claude model. The main paper describes a theoretical quantum algorithm that solves certain lattice problems behind ML-KEM and ML-DSA faster than known methods, but only when the problems are scaled in a particular way. It exploits the built-in structure that makes those standards efficient.

The release followed rumours that an AI lab had broken 2048-bit RSA. The research does not involve RSA. The other three papers strengthen the security case for lattice schemes that lack that structure. Anthropic reported no better classical attacks on any widely used lattice system.

The Cryptography Incident Review Group, a new body of cryptographers, assessed the work. It said the attack costs far more than existing methods against ML-KEM and ML-DSA, which are already out of practical reach. It also needs large-scale quantum computation, which is costlier than classical computation of similar scale.

The group expects the attack to improve soon and says the open question is whether improvements will cut the cost of breaking the NIST standards. Its advice is to keep migrating to PQC, use the strongest security level each application allows, combine algorithms built on different mathematics, and design systems that can swap schemes quickly.
