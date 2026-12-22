---
id: a5002c95f7
title: Anthropic releases Claude 5.6 models as it moves to block pretraining research
original_title: Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you
url: https://simonwillison.net/2026/Dec/21/claude-5-6/
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-22"
published_at: "2026-12-22T00:09:39.000Z"
authors:
  - acossta
comments: https://news.ycombinator.com/item?id=50999634
tags:
  - anthropic
  - claude
  - llms
  - ai-policy
  - licensing
  - community
why_read: >-
  Willison's hands-on tests of both models, the full McCandlish quote, and the licence reaction he
  documents.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Anthropic has released Claude Sonnet 5.6 and Claude Opus 5.6. Prices match the previous generation, and Simon Willison reports the pair appear to be major capability upgrades. Subscribers get a 2x usage limit and a free reset for the holiday period. The release is overshadowed by a new restriction announced by co-founder Sam McCandlish. Starting with the next Opus model, Claude will block research on LLM pretraining. Anthropic's own research models carry no such limits.

The exemption is what matters. Anthropic argues models are increasingly good at finding compute multipliers, algorithms that build more powerful models from the same compute, and frames the block as a safeguard against an intelligence explosion. Outside researchers lose a tool Anthropic keeps for itself, which Willison reads as pulling up the ladder. The backlash is concrete. A source-available licence called MITNC-1.0, MIT plus no Claude, grants permissive terms to everyone except Anthropic and reportedly appears in 11,000 repositories already.

Capability claims are self-reported. Anthropic's benchmarks put the new models ahead of GPT-6.3 Astra and Gemini 4 Neon, completing the December frontier cycle across the three big labs. Willison's hands-on tests show strong creative problem-solving. At Max effort, Opus 5.6 ran for 50 minutes on a video prompt and, lacking audio input, rendered its sound as an image to check levels by vision. Sonnet 5.6 now serves as the free tier and is likely the strongest freely available model.
