---
id: e8bda1f18e
title: Cloudflare removes pledge that customer data is never used to train LLMs
original_title: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data
url: https://news.ycombinator.com/item?id=51016411
source: Hacker News (100+ points)
kind: community
section: industry
date: "2026-12-23"
published_at: "2026-12-23T00:28:03.000Z"
authors:
  - brushfoot
comments: https://news.ycombinator.com/item?id=51016411
tags:
  - cloudflare
  - llms
  - data-privacy
  - ai-gateway
  - workers-ai
  - community
why_read: >-
  The thread links both archive snapshots and names the October model releases that likely forced
  the wording change.
rank: 11
interest_score: 6.3
depth_score: 4
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Cloudflare's Responsible AI page has dropped a sentence that was present on December 8 and gone by the next Internet Archive snapshot on December 15. The sentence read: "What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs." Both clauses were removed together. A commenter attributes the change to Clef and Clef-flash, Cloudflare models released in October and described in the thread as fine-tuned Qwen.

The removal matters to anyone routing inference through AI Gateway or running Workers AI. Cloudflare could have kept the second clause, the assurance about customer data, and dropped only the claim that it trains no models of its own. It removed both. Commenters also flag an RL fine-tuning feature that runs on AI Gateway traffic, with no public statement on whether it trains only on a customer's own traffic.

A deleted sentence is not proof that customer data now trains models. The plausible trigger is that the October releases made the first claim false. The binding terms sit in the DPA and the AI Gateway and Workers AI conditions rather than the trust page, and nothing in the thread shows those documents answer the question.
