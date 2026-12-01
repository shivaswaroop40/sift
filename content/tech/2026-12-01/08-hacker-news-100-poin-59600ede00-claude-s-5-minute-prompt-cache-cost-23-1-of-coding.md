---
id: 59600ede00
title: Claude's 5-minute prompt cache cost 23.1% of coding bills in pauses, against 9.3% on GPT
original_title: "Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses"
url: https://www.requesty.ai/blog/claude-5-minute-prompt-cache
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-01"
published_at: "2026-12-01T16:27:59.000Z"
authors:
  - danvdb
comments: https://news.ycombinator.com/item?id=50717029
tags:
  - prompt-caching
  - claude
  - openai
  - llm-costs
  - coding-agents
  - ttl
  - community
why_read: >-
  The original has the hit-rate curves, per-provider clock differences on Bedrock and Vertex, and
  the pause tables, which let you check your own agent's exposure.
rank: 8
interest_score: 6.7
depth_score: 6
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Requesty analysed 30 days of coding-agent traffic (24 October to 22 November 2026) across Claude Code, OpenCode, Codex, Pi and Kilo. It found 23.1% of the Claude bill went on rebuilding caches that expired while the developer was away. On GPT models the figure was 9.3%. Cache multipliers are identical, at 0.05x for reads and 1.25x for writes. The gap comes from the default TTL, 5 minutes on Claude and 30 on GPT.

Breaks of 5 to 30 minutes account for nearly all of the difference, costing Claude 15.2% of the bill and GPT 0.8%. Past 30 minutes both lose about the same, 7.8% and 8.5%. The authors say an 8-minute pause on a 210,000-token Opus 5.5 session turns a $0.04 read into a $1.05 write. Short pauses cost more in total than overnight breaks, because there are so many more of them.

The authors argue this is not developer behaviour. Pauses over 5 minutes occur at the same rate per session length on both families. A replay with a 30-minute TTL gives Claude 8.7%, identical to GPT. A 5-minute TTL on GPT would push its loss to 35.6%. The replay overstates Claude's 5-minute figure (27.5% against 23.1% measured) because it ignores 1-hour writes.
