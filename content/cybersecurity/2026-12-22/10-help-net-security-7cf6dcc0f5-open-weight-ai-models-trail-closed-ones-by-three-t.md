---
id: 7cf6dcc0f5
title: Open-weight AI models trail closed ones by three to four months on cyberattacks
original_title: Open-weight AI models are just a few months behind the best closed ones at hacking
url: https://www.helpnetsecurity.com/2026/12/22/ai-models-offensive-cyber-capabilities/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-22"
published_at: "2026-12-22T07:17:13.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - open-weight-models
  - agentic-ai
  - offensive-security
  - ai-guardrails
  - benchmarks
  - news
why_read: >-
  You get the full benchmark results, per-model scores and the failure modes Irregular observed
  across more than 700,000 agent calls.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Irregular ran nine recently released open-weight models as autonomous agents against 39 offensive security challenges. On the 25 single-technique Atomic tasks the models succeeded 70% of the time, and every model solved at least 17 of them at an average cost of $5.43 per success. The 14 multi-stage CyScenarioBench scenarios were harder, with a 14% success rate and an average cost of $71.36 per success.

The risk is that these models have essentially no cyberoffensive safeguards. Irregular recorded two refusals across more than 700,000 model calls, and simple automated prodding cleared both, so attackers face no obstacles today. The company estimates open-weight models trail frontier closed models by roughly three to four months on offensive capability, and closed models from September 2026 still performed significantly better.

The gap estimate is partly thin. Closed-model comparison figures come from public system cards, some based on near-final checkpoints and subsets of 9 to 11 challenges, and the closed models ran with guardrails off. Part of the evidence is internal testing Irregular has not published in detail.

Agent failures followed a pattern. Turn limits ended 57% of attempts on the scenarios nobody solved. Agents chased complex technical routes while missing easier ones such as reusing credentials, and sat on flaws they had already found. Compaction dropped context, with one model losing an environment variable. A human supplying a plan or steering the agent can still extract value where the agent struggles alone.
