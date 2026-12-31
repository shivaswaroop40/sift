---
id: 34c37e374d
title: New 3-state 3-color Turing machine pushes BBB(3,3) past 10↑↑↑3
original_title: BBB(3, 3) > 10 ↑↑↑ 3
url: https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html
source: Hacker News (100+ points)
kind: community
section: papers
date: "2026-12-31"
published_at: "2026-12-30T22:09:49.000Z"
authors:
  - nickdrozd
comments: https://news.ycombinator.com/item?id=51125212
tags:
  - busy-beaver
  - turing-machines
  - computability
  - undecidability
  - spinout
  - community
why_read: >-
  The original gives the champion's full transition table, the spinout analysis, and the comparison
  against mxdys's BBB(6,2) bound.
rank: 9
interest_score: 6
depth_score: 7
novelty_score: 8
utility_score: 3
scored: true
model: glm-5.3
---

Nick Drozd has found a new champion for the Beeping Busy Beaver game. A 3-state, 3-color Turing machine, started on a blank tape, quasihalts after pentationally many steps, giving BBB(3, 3) > 10↑↑↑3. He found it on 15 November. The machine does nothing exotic at the end. It spins out, stuck in a single-step loop on its C0 instruction, moving away from all marks on the tape.

Quasihalting means every instruction that eventually stops running has already stopped. Scott Aaronson posed this variant in 2020. It is super-undecidable, a step beyond the classic game's ordinary undecidability, and there is no general way to tell whether a running machine has quasihalted even when it has. Spinout and halting are equivalent for computability purposes, since an oracle for one decides the other. In practice, decider methods are less effective against spinout, and the resulting numbers run higher.

The tape at spinout is tidy. All marks form one contiguous block of 2s, of length S, where 2↑↑2↑↑2↑↑5 < S < 2↑↑2↑↑2↑↑6. The champion differs from the 2025 record holder, which gave BBB(3, 3) > 10↑↑6, at a single instruction, A1. Filling that slot with 0LB, 1LA or 2LB yields quasihalt times near 2↑↑9, 2↑↑2↑↑5 and 2↑↑2↑↑2↑↑5. Every current BBB champion except the 2x2 and 2x3 cases spins out, and that cannot last.

The record does not settle whether BBB(3, 3) or BBB(6, 2) is larger. Mxdys showed in 2025 that BBB(6, 2) also exceeds 10↑↑↑3, and neither true value is known. Drozd notes the BBB(6, 2) lower bound is both significantly larger than this one and roughly equal to it, depending on the scale of comparison.
