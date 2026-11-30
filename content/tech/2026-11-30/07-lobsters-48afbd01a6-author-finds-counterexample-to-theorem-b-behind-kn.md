---
id: 48afbd01a6
title: Author finds counterexample to Theorem B behind Knuth's Algorithm D long division
original_title: A decades-old bug in Knuth's long division
url: https://kolja.rs/algorithm-d/
source: Lobsters
kind: community
section: papers
date: "2026-11-30"
published_at: "2026-11-29T18:48:55.000Z"
authors:
  - kolja.rs by nk_kolja
  - kolja.rs by nk_kolja
comments: https://lobste.rs/s/jdzzdn/decades_old_bug_knuth_s_long_division
tags:
  - knuth
  - long-division
  - multiprecision
  - algorithm-d
  - llvm
  - cryptography
  - community
why_read: >-
  You get a worked case of a published proof failing in practice, plus an llvm implementation note,
  if the full post delivers the details its contents promise.
rank: 7
interest_score: 6.3
depth_score: 7
novelty_score: 8
utility_score: 4
scored: true
model: claude-sonnet-5-5
---

A developer implementing Algorithm D from Knuth's The Art of Computer Programming, Vol. II, found that the proof of Theorem B felt unnatural. He tried to prove it himself, failed, and the failure produced a counterexample to the algorithm. The post says it passed as correct for decades, and that a corrected theorem now carries his name.

He was building a prime-field arithmetic library for cryptography, with fixed-size multiprecision integers and constant-time operations. Division was the last missing piece. Crypto libraries generally avoid the divide instruction, since a multiply costs a cycle or two and pipelines, while a divide can cost up to twenty cycles and usually does not.

The visible text is only the introduction and the start of the background. It sets up limbs in base b, the 2/1 hardware divide, and the split into long, medium and short division. The bug itself, how it stayed hidden, and the claimed llvm issue are listed in the contents but not shown here.
