---
id: 033fe4b898
title: Glibc cbrt breaks monotonicity for near-equal doubles
original_title: Glibc cbrt is not monotonic
url: https://nick-black.com/dankwiki/index.php/Glibc_cbrt_is_not_monotonic
source: Lobsters
kind: community
section: systems
date: "2026-12-27"
published_at: "2026-12-26T15:02:29.000Z"
authors:
  - nick-black.com via fanf
  - nick-black.com via fanf
comments: https://lobste.rs/s/h30ad1/glibc_cbrt_is_not_monotonic
tags:
  - glibc
  - floating-point
  - libm
  - cbrt
  - monotonicity
  - community
why_read: >-
  A minimal reproducer, the glibc manual's accuracy text, the cbrtf source, and the history of cube
  root in C, though it cuts off before the conformance verdict.
rank: 7
interest_score: 6
depth_score: 7
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

A developer sorting a numeric list and printing the cube root of the sort key found output that looked unsorted. The cause was glibc's cbrt, which does not preserve monotonicity. A minimal example uses two doubles, 3812728.8723485488 and 3812728.8723485493, differing by a few parts in a quadrillion. The first compares less than the second, but the same comparison fails on their cube roots.

The practical risk is narrow but real. Glibc's manual states it does not aim for monotonicity where not implied by its accuracy goals, and it does not aim for correctly rounded results outside sqrt, fma, rint and string conversions. Code that sorts on a value and prints a transform of it, or assumes order survives a libm call, rests on no guarantee. The manual also admits some functions miss even the stated goals.

The implementation is a frexp reduction plus a rational approximation built from raw constants such as 0.492659620528969547, at least in glibc 2.40's architecture-independent cbrtf. The lineage runs from Kahan and Ng's 2.10BSD code, which already promised at most 0.7 ulp of error, through Sun's FDLIBM to XPG4v2 in 1994 and C99. C23 defines cbrt in one sentence; the harder requirements sit in IEEE 754 2019, which is not part of C. The post cuts off mid-sentence on conformance.
