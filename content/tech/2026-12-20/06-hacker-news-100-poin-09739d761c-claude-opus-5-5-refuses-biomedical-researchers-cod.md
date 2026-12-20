---
id: 09739d761c
title: Claude Opus 5.5 refuses biomedical researchers' code, flagging sessions as bio
original_title: "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code"
url: https://news.ycombinator.com/item?id=50968353
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-20"
published_at: "2026-12-19T18:29:30.000Z"
authors:
  - f6v
comments: https://news.ycombinator.com/item?id=50968353
tags:
  - anthropic
  - claude
  - safeguards
  - bioinformatics
  - llms
  - community
why_read: >-
  The original thread has the refusal messages, matching anecdotes from other labs, and competing
  explanations for the change.
rank: 6
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A biomedical postdoc reported on Hacker News that Opus 5.5 now refuses to touch their code. Their group analyses human blood cells and trains deep learning models on the data. They use a Claude for Science subscription, a $100 pro plan at a heavy discount, which worked well for two months. Days before posting, sessions began returning a message that safeguards had flagged them, citing "[bio]". The work is steady-state data from healthy donors. It also refused a grant proposal for a generic bioinformatics tool. Fable 5.2 still works.

For engineering teams, the story is a reminder that a provider can narrow a model's behaviour overnight and without notice. The flag is broad enough to catch routine data analysis and grant writing, not just work with a plausible safety risk. If your tooling assumes one model will keep doing a class of task, a classifier change on the vendor side can break that assumption between releases.

Other reports in the thread point the same way but stay anecdotal. A microbiology grad student says Opus 5.5 has bounced more of their wet lab and bioinformatics prompts over the past month, inconsistently, while Opus 5 helped design primers to amplify a bacteriophage gene from wastewater. Commenters speculate Anthropic is gating valuable capabilities behind enterprise contracts. That theory is unverified, and Anthropic has not answered in the thread.
