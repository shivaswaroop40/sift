---
id: 8594ce7153
title: Neutrino-2 shrinks a 26B reasoning model to 4.8 GB, keeping 98.8% of the original's scores
original_title: "Neutrino-2: Frontier 26B Reasoning in 4.8 GB"
url: https://www.fermionresearch.com/research/neutrino-2/
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-24"
published_at: "2026-12-24T06:01:58.000Z"
authors:
  - thrtythreeforty
comments: https://news.ycombinator.com/item?id=51033885
tags:
  - quantisation
  - llm-compression
  - reasoning
  - on-device
  - benchmarks
  - community
why_read: >-
  The full nine-benchmark scoreboard, speed figures on Apple silicon and H100, and the
  intelligence-density table against other sub-2-bit releases.
rank: 7
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Fermion Research has released Neutrino-2, a 26.4-billion-parameter reasoning model compressed to 4.8 GB, roughly 11 times smaller than its 16-bit weights. It is built on Inkling-2-Mini from Thinking Machines Lab. Across nine reasoning, math, coding, tool-use and multilingual benchmarks it keeps 98.8% of the 19.5 GB official release's average, ties on MATH-500, and beats the release on HumanEval+, BFCL and MGSM. It ran all 11,689 evaluation prompts without a repetition loop. Fermion claims it beats open models up to 142 times its size.

The compression matters because the base model is looped. Part of the network runs repeatedly on every token, so quantisation error feeds back into itself and compounds across long reasoning chains. Fermion says community builds fall back to 4-bit and 8-bit for much of the network and stall between 7 GB and 9 GB. Neutrino-2 keeps the full reasoning loop at 4.8 GB.

On a fanless 16 GB Apple M5 MacBook Air it sustains 102.1 tokens per second, with single steps at 150. On CPU cores alone it runs at 17.3 tokens per second. With Fermion-KV, a new KV-cache compression, the full 131,072-token context fits in 6.3 GB of RAM. One NVIDIA H100 serves it at 2,073 tokens per second.

Retention is uneven, and every number is self-reported. GPQA-Diamond falls from 85.61% to 78.79%, the largest loss at 92% retained, and strict IFEval drops to 96.4%. Fermion claims the highest intelligence density of any open model at 16.8 points per GB. The supplied text also cuts off mid-sentence, so the compression method behind the figures is not described.
