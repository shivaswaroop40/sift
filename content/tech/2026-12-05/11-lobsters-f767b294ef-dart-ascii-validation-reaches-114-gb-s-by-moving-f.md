---
id: f767b294ef
title: Dart ASCII validation reaches 114 GB/s by moving from scalar loop to SIMD
original_title: ASCII Validation from 2.5 to 114 GB/s with SIMD
url: https://modulovalue.com/blog/vectorizing-ascii-decoding/
source: Lobsters
kind: community
section: systems
date: "2026-12-05"
published_at: "2026-12-05T02:27:35.000Z"
authors:
  - modulovalue.com by modulovalue
  - modulovalue.com by modulovalue
comments: https://lobste.rs/s/1xfdnt/ascii_validation_from_2_5_114_gb_s_with_simd
tags:
  - simd
  - dart
  - performance
  - ascii
  - swar
  - optimisation
  - community
why_read: >-
  You get a step-by-step account of which low-level changes pay off in a managed language, with
  measured numbers for each, plus a clear note on how ASCII decoders disagree on high bytes.
rank: 11
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The author rewrites a strict ASCII validator in Dart over ten steps, starting from a byte-by-byte loop at about 2.5 GB/s and ending at 114 GB/s. Numbers come from an M3 MacBook Air with ahead-of-time compilation, using the best of five rounds of roughly 10 ms.

The early steps are modest. Removing the branch by ORing bytes into an accumulator gains only 13 to 15%, because valid input never takes the branch. Reading the buffer as 64-bit words (SWAR, SIMD within a register) reaches 17 GB/s from 4 KiB upward, about 6x faster, with no SIMD types.

Later steps move to Dart's 128-bit Int32x4 vectors, use anyTrue as the per-vector test, hoist constants, test less often, unroll, and remove bounds and interrupt checks. The source text is truncated before step 3, so those gains are not shown here.
