---
id: 34c89dcd98
title: Kol-Ot font adds spoken Hebrew vowels offline via a 3-pass GSUB prefix peeler
original_title: "Kol-Ot: an OpenType font that adds spoken Hebrew vowels offline"
url: https://kol-ot.org/en/
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-30"
published_at: "2026-12-30T12:10:24.000Z"
authors:
  - kol-ot.org by sagi
  - kol-ot.org by sagi
comments: https://lobste.rs/s/qhmynj/kol_ot_opentype_font_adds_spoken_hebrew
tags:
  - opentype
  - fonts
  - hebrew
  - gsub
  - text-shaping
  - community
why_read: The project page details the 3-pass GSUB design and the word and stem data the font runs over.
rank: 5
interest_score: 6.7
depth_score: 8
novelty_score: 8
utility_score: 4
scored: true
model: glm-5.3
---

A developer has built Kol-Ot, an OpenType font that adds spoken Hebrew vowels to unpointed text offline. The idea came from watching their child struggle with the jump from pointed books to regular unpointed Hebrew, and from Say Sans, which does something similar for English. The author wanted to see how far OpenType shaping tables could be pushed for an abjad.

The hard part is OpenType's lookup limits. Hebrew stacks clitic prefixes, the letters ו, ש, ה, ב, כ, ל, מ and their combinations, onto words, so a flat dictionary of forms runs past those limits quickly. Kol-Ot instead runs a 3-pass GSUB prefix peeler over about 83,000 exact words and 52,000 stems, roughly 900,000 forms in total.

For tool builders, the interesting part is where the logic sits. The prefix peeling runs inside the font's GSUB tables, so the vowels appear offline wherever the font is used, with no network call. The project doubles as a stress test of how much computation OpenType shaping can carry.
