---
id: b366571665
title: Claude API models cost more per task than rivals at matching token prices
original_title: Don't pay Claude API rates
url: https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-20"
published_at: "2026-12-19T22:47:07.000Z"
authors:
  - lukasschwab
comments: https://news.ycombinator.com/item?id=50971112
tags:
  - anthropic
  - openai
  - llm-pricing
  - cost-per-task
  - benchmarks
  - community
why_read: >-
  You get the interactive per-task cost plots, a swap table of cheaper higher-scoring alternatives
  for each Claude model, and the caveats about benchmark choice.
rank: 2
interest_score: 6.7
depth_score: 6
novelty_score: 6
utility_score: 8
scored: true
model: glm-5.3
---

An analysis of Artificial Analysis's Intelligence Index finds only one Anthropic model, Claude Fable 5.2, on the cost-intelligence Pareto frontier, and only because it posts the top index score. Every other Claude model is beaten on both cost and intelligence by a competitor. OpenAI and Anthropic charge the same per-token rates for their flagships, $40 per million input tokens and $8 per million output. The gap comes from tokens per task. Claude models use many more tokens to finish the same work.

For anyone paying Claude API rates, per-token price parity hides a large per-task cost gap. On this index, task budgets between $0.25 and $25 get the most intelligence per dollar from OpenAI models. Above that, Fable 5.2 costs 4.3 times GPT-6.3 Astra for 0.74 extra index points. The author dropped Claude from his own benchmarking after the API proved too expensive for the results. He suggests GPT-6.3 Sol at max effort over Sonnet 5.5 at high effort, which scores 20 points higher and costs 38% less.

The claims are soft in places. The author concedes that benchmarks are sloppy and that a rival meta-index, Vals Index, ranks Claude more competitively. Competitor prices may reflect subsidies rather than the true cost of inference compute. Pricing also shifts with commercial strategy, so the picture may not hold for long.

There is a methodological point for anyone publishing benchmarks. Logarithmic cost axes keep cheap and expensive models on one plot, but they show cost differences inconsistently to a decision-maker. The author rebuilt the index scatter plot on a linear per-task scale, which better matches how users pick models for jobs. He asks publishers to offer linear views and raw rollout-level data.
