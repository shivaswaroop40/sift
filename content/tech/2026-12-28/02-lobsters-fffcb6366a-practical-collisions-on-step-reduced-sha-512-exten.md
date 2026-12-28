---
id: fffcb6366a
title: Practical collisions on step-reduced SHA-512 extended from 36 to 38 steps
original_title: New Collision Attacks on SHA-512
url: https://eprint.iacr.org/2026/3595
source: Lobsters
kind: community
section: papers
date: "2026-12-28"
published_at: "2026-12-27T13:50:58.000Z"
authors:
  - eprint.iacr.org via ahobson
  - eprint.iacr.org via ahobson
comments: https://lobste.rs/s/qt3qth/new_collision_attacks_on_sha_512
tags:
  - sha-512
  - sha-2
  - cryptanalysis
  - collisions
  - hash-functions
  - community
why_read: >-
  Full complexity figures plus the message-difference and SAT search techniques behind the first
  practical 37- and 38-step SHA-512 collisions.
rank: 2
interest_score: 7
depth_score: 8
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

Sitong Yuan and Hongbo Yu of Tsinghua University report the first practical standard-IV collision attacks on 37- and 38-step SHA-512. Practical collisions previously stopped at 36 steps, with 37 to 39 steps only theoretical. The work combines new message-difference structures with a SAT-based characteristic search and message-modification algorithms. The 37-step cost falls from a theoretical 2^75.2 to 2^52.39 compressions, and 38 steps to 2^53.58, both verified with concrete colliding message pairs.

Full SHA-512 runs 80 steps, so the deployed hash is not broken and nothing needs migrating. Reduced-round results are how cryptographers track the remaining security margin, and that margin has narrowed. The memory footprint is modest, 99.29 MiB at 37 steps and 7.06 GiB at 38, so the attacks run on commodity hardware. Systems using SHA-512 for integrity or key derivation are unaffected.

The 39-step result is a weaker model. It improves the theoretical cost to 2^93.01 compressions with 40 MiB and no precomputation, but the verification is a semi-free-start collision, where the attacker fixes the intermediate chaining state. That is a relaxed setting compared with the standard-IV results at 37 and 38 steps.
