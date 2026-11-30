---
id: 2b971890a4
title: LLM agents backdoor vision-language models by editing weights, no training needed
original_title: "TrojanMaxxing: One-shotting VLM backdoors with weight-space programming"
url: https://arxiv.org/abs/2611.27425
source: Hacker News (100+ points)
kind: community
section: papers
date: "2026-11-30"
published_at: "2026-11-29T17:12:02.000Z"
authors:
  - hvp1621
comments: https://news.ycombinator.com/item?id=50689903
tags:
  - vlm
  - backdoors
  - supply-chain-security
  - weight-space-programming
  - llm-agents
  - model-security
  - community
why_read: >-
  Read the paper for the agents' editing strategies, the models and benchmarks tested, and whether
  any defences were evaluated, none of which the abstract states.
rank: 2
interest_score: 6.7
depth_score: 7
novelty_score: 8
utility_score: 5
scored: true
model: claude-sonnet-5-5
---

A paper from Dabholkar, Patel, Polychronakis and Bagchi describes TrojanMaxxing. It treats backdooring a vision-language model as a weight-space programming task. An LLM agent inspects the weights, makes targeted edits, and co-designs an imperceptible visual trigger. No gradient-based optimisation or training is involved.

The authors report attack success rates of 93% to 100% on content moderation and 78% to 100% on OCR, while clean accuracy is maintained. They used Claude Opus 5.5 and Mythos 5.2 agents. They also analyse the strategies the agents chose and evaluate the trojaned models on several benchmark datasets.

The point for practitioners is the cost of the attack. Planting a backdoor used to need a training run and data. The paper claims it can be done by asking an agent to do it. That lowers the bar for anyone who can modify a checkpoint before it is shared or deployed.

This is an abstract only, so the details are unverified here. The abstract does not say which VLMs were tested, how many weights were edited, or whether existing backdoor detection catches these edits. The success ranges are wide, and the benchmarks are not named.
