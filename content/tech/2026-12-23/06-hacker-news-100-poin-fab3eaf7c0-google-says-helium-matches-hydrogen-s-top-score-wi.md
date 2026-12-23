---
id: fab3eaf7c0
title: Google says Helium matches Hydrogen's top score with 40% fewer tokens
original_title: Google got Gemini back to the frontier
url: >-
  https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-23"
published_at: "2026-12-22T19:47:35.000Z"
authors:
  - xnx
comments: https://news.ycombinator.com/item?id=51012173
tags:
  - gemini
  - google-deepmind
  - llm
  - agents
  - post-training
  - efficiency
  - community
why_read: >-
  You get Google's own token, cost and safety numbers for Helium and Neon, plus the post-training
  process behind the recent release run.
rank: 6
interest_score: 6.3
depth_score: 7
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Google DeepMind has published a Q&A with Melvin Johnson, the VP leading Gemini post-training. He says Gemini 3 had real gaps once agentic coding took off, so his team rebuilt coding and agentic data, the post-training recipe and the evaluation pipelines from scratch. Fast iteration on Flash 3.5 through 3.8 ran in parallel with the team's most ambitious pre-training run, producing back-to-back releases from Argon and Carbon through Hydrogen, Neon, Titanium and Helium.

The figures that matter to practitioners concern Helium, the efficiency model. At its default thinking setting it matches Hydrogen's top intelligence score while using more than 40% fewer output tokens. Google's internal coding tests put estimated costs 20% to 30% lower at medium thinking, and developers cancel or revert its edits 40% less often. The intended pattern is Neon planning and coordinating open-ended work while Helium runs as a parallel subagent.

Google also publishes agent discipline numbers. Neon cut under-service by 43% and overreach by 13% compared with Carbon. Neon records a 0.09% misaligned action rate on the agentic safety suite and a 99.2% pass rate on agent honesty, taking shortcuts on 2.45% of coding tasks. Helium takes a misaligned action in fewer than 1 in 1,000 multi-step agent runs and cuts coding shortcuts to 1.2% of tasks, against 3.2% for Hydrogen.

Every figure comes from Google's own internal evaluations and its published safety report, inside a promotional Q&A. No independent benchmarks are cited. Johnson also says more than 100,000 Google engineers moved to an agent-first workflow with daily blind tests, and that what breaks today becomes tomorrow's training tasks. That internal feedback loop is the stated mechanism behind the release pace.
