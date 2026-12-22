---
id: 68c08a3309
title: Anthropic launches Opus 5.6 and Sonnet 5.6 with sharp coding gains at unchanged prices
original_title: Opus 5.6 and Sonnet 5.6
url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-22"
published_at: "2026-12-21T19:36:02.000Z"
authors:
  - _hmj
comments: https://news.ycombinator.com/item?id=50995718
tags:
  - anthropic
  - claude
  - llms
  - agentic-coding
  - benchmarks
  - safeguards
  - community
why_read: >-
  The original carries the full benchmark tables, the safeguard scope and links to the system card
  and updated constitution.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

Anthropic has released Claude Opus 5.6 and Sonnet 5.6, both priced the same as their 5.5 predecessors. Opus 5.6 scores 57.6% on FrontierCode 2.0 Main, up from 47.3% for Opus 5.5 and ahead of GPT-6.3 Astra at 44.1%. It also posts 73.0% on Terminal-Bench 4.1 and 63.0% on AutomationBench 1.5, up from 27.0%. Sonnet 5.6 reaches 52.1% on FrontierCode and is now the default model on the Free plan.

For teams running coding agents, the Opus jump matters most. Anthropic credits improved vision and spatial awareness, which it says helps with simulations, front-end work and 3D models, including the new Claude 3D Builds artifact type. Both models are rolling out in Claude Duet. Eligible paid plans get usage limits raised up to 2x from December 21 to January 3.

The safeguards are the main operational risk. They cover biology, cybersecurity, cryptography and LLM pretraining research, and redirect flagged requests to an earlier model. Anthropic calls them conservative, admits they may block valuable work, and held back the general release of Opus 5.6 to strengthen them. Separately, several benchmark figures are Anthropic's own runs, and Sonnet 5.6 slipped slightly on Terminal-Bench 4.1, scoring 67.9% against Sonnet 5.5's 68.8%.
