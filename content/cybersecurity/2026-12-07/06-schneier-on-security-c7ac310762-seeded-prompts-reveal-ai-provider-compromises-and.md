---
id: c7ac310762
title: Seeded prompts reveal AI provider compromises and prompt retention by inference resellers
original_title: Privacy Violations in LLMs
url: https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html
source: Schneier on Security
kind: blog
section: threat-research
date: "2026-12-07"
published_at: "2026-12-07T12:03:20.000Z"
authors:
  - Bruce Schneier
comments: null
tags:
  - llm
  - privacy
  - data-leakage
  - canary-tokens
  - supply-chain
  - inference-marketplace
  - blog
why_read: >-
  The original has the full methodology and provider-level detail, which this short post only
  summarises, so read it before judging how far the findings apply to your own AI vendors.
rank: 6
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Researchers sent about two million prompts to widely used AI services between July and November 2026. Each contained unique URLs and canary token credentials, including canary AWS credentials. They then watched where those secrets appeared after inference.

They report three findings. Data from at least three AI providers appeared to be exposed, as seeded credentials were used in attempts to reach controlled test systems and canary AWS accounts. Resellers on an inference marketplace could view and retain customer prompts using standard logging, with no vulnerability exploited.

They also report providers that appeared not to honour privacy settings or published policies. Prompts sent to U.S.-based providers reached Chinese AI organisations. Unique URLs were fetched months after a single request. One seeded link turned up in an internal company chat in China.
