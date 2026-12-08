---
id: 23c86d4cdb
title: Researchers extract all parameters of GPT-2 small using 750 million queries
original_title: Full-parameter Extraction of GPT-2
url: https://arxiv.org/abs/2612.10948
source: arXiv cs.CR
kind: paper
section: papers
date: "2026-12-08"
published_at: "2026-12-08T05:00:00.000Z"
authors:
  - Shi Tang
  - Sunan Wang
comments: null
tags:
  - model-extraction
  - gpt-2
  - llm-security
  - transformers
  - arxiv
  - paper
why_read: >-
  Read the paper for the query model, the recovery method and the error figures, which show how far
  exact extraction of a transformer can go under these access assumptions.
rank: 7
interest_score: 7
depth_score: 8
novelty_score: 8
utility_score: 5
scored: true
model: claude-sonnet-5-5
---

The paper claims a functionally equivalent extraction of GPT-2 small (124 million parameters, twelve blocks, 144 attention heads, 36,864 GELU neurons). It needs 7.5×10^8 queries and about 15 hours on one NVIDIA A100 GPU. The attacker picks input vectors after the embedding layer and receives float64 logits at the last position.

The recovered model is in canonical form. It includes the readout for all 50,257 tokens and all 1,024 position vectors, with every head and neuron placed in the correct block. Relative parameter errors are at most 5.5×10^-7 for heads and 8.7×10^-5 for neurons.

On 204,800 positions of real text, the extracted model predicts the same next token as GPT-2 small at every position. Both models have a perplexity of 29.02, differing by a relative 2.2×10^-7.
