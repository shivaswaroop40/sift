---
id: ea90b789fa
title: Anthropic and OpenAI say their models found weaknesses in widely used cryptography
original_title: Joint statement from Anthropic and OpenAI on recent advances in cryptography
url: https://www.anthropic.com/news/joint-statement-cryptography
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-06"
published_at: "2026-12-05T17:22:31.000Z"
authors:
  - aghuang
comments: https://news.ycombinator.com/item?id=50775641
tags:
  - cryptography
  - post-quantum
  - anthropic
  - openai
  - security
  - disclosure
  - community
why_read: >-
  You get the companies' own account of the disclosure, their migration deadline and the NSA
  guidance they point to, though the statement gives no technical detail to check.
rank: 3
interest_score: 7
depth_score: 5
novelty_score: 9
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers at Anthropic and OpenAI say they separately found weaknesses in some cryptography that protects the internet while testing unreleased models. The statement says the flaws are in the underlying mathematics and have always existed. It does not name the affected algorithms, the methods, or when the discoveries were made.

Both firms reported the findings to the US government and consulted on what to disclose and when. They say NIST's post-quantum standards are unaffected because they rely on different mathematics. They also say the findings are not an immediate threat to the public and are unrelated to Anthropic's recent lattice cryptography papers.

Both companies are moving their own migration to post-quantum cryptography forward from several years out to the first half of 2027, with critical systems finishing earlier. They have restricted access to the findings and added safeguards to stop their models helping develop new attacks. The claims are unverified, since no technical detail is published.
