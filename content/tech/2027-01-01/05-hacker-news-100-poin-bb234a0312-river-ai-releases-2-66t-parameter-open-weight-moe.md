---
id: bb234a0312
title: River AI releases 2.66T-parameter open-weight MoE claiming 57% MFU at 50× sparsity
original_title: "River-1-Base: 2.66T-parameter open-weight model"
url: https://river.ai/river-1-base
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2027-01-01"
published_at: "2026-12-31T18:35:42.000Z"
authors:
  - jasondavies
comments: https://news.ycombinator.com/item?id=51136885
tags:
  - moe
  - open-weights
  - pretraining
  - sparsity
  - gpu-efficiency
  - community
why_read: >-
  The original gives the full architecture specification, a sparsity comparison table across public
  MoEs, and the training economics behind the 57% MFU claim.
rank: 5
interest_score: 6.7
depth_score: 4
novelty_score: 9
utility_score: 7
scored: true
model: glm-5.3
---

River AI has released River-1-Base, an open-weight mixture-of-experts model with 2.66 trillion total parameters and 52.8 billion active per token, a 50.4× sparsity ratio, and a native one-million-token context. The company says a four-person team built it in about 60 days on 2,304 NVIDIA GB300 GPUs, consuming roughly 1.38 million GPU-hours, or about $7.5M at an example $5.45 per hour rate. Weights are on Hugging Face under a licence that requires downstream models keep "River" in their name.

The technically notable claim is sustained hardware efficiency at extreme sparsity. River reports 57.3% sustained MFU and 97.7% rolling 24-hour goodput on the GB300 run, which it says is more than double prior open MoE runs on Blackwell racks. Public MoEs sit between 10× and 35× sparsity, and pushing higher shrinks per-expert matrix multiplies while increasing all-to-all dispatch traffic, normally dragging utilisation to 20% to 35% MFU. DeepSeek-V3 is estimated near 35% on H800, and Marin Mochi 535B published 21% to 24% on GB200.

Each of the 62 layers routes across 1,536 fine-grained SwiGLU experts with 16 active per token, over a four-stream residual highway. Attention mixes local GQA and global projected MLA at 3:1, with a 576-byte-per-token FP8 KV cache. Layers 1 and 30 add 234.7 billion parameters of Engram conditional memory. Training used 15.42 trillion tokens, about half the compute of the 33T-token DeepSeek-V4-Pro-Base and an estimated 7× to 13× less than Kimi K3.1 Pro.

The quality claims are thinner. They rest on a private eval set measuring held-out loss in raw UTF-8 bits per byte, not public benchmarks, and the claim of beating models trained with 2× to 10× more pretraining compute is River's own. Comparisons against external models with undisclosed token counts, such as Amazon Ergo and Kimi K3.1 Pro, use hypothetical 500-TPP budget estimates. The announcement cites no independent evaluation.
