---
id: b5cc5dffa1
title: Uber tests agent skills with blind A/B comparisons, and one data warehouse skill won 87%
original_title: How Uber Tests Whether Agent Skills Improve Results
url: >-
  https://www.infoq.com/news/2026/12/uber-agent-skills/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-09"
published_at: "2026-12-09T11:40:00.000Z"
authors:
  - Eran Stiller
comments: null
tags:
  - agents
  - uber
  - evaluation
  - opentelemetry
  - developer-tooling
  - llm-testing
  - news
why_read: >-
  The original has Uber's diagrams of the comparison method and the six-layer config merge, which
  the summary only describes in words.
rank: 10
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Uber Engineering has described how it checks whether an agent skill improves a task. It runs the same prompts with and without the skill in an isolated environment. A judge then picks the better output without knowing which run used the skill. Uber also strips parts of the instructions to see whether the skill still helps as models change.

In one test, a skill for querying Uber's data warehouse won 87% of comparisons. Runs without it made 13% more tool calls, had six times as many tool errors and took 31% longer. Uber notes that this shows the skill helped on the tested prompts only. It does not show the agent followed the intended procedure, so Uber also inspects which skills and tools were invoked, and in what order.

Governance is tiered. Uber has over 5,000 shared skills, about 100 of them in a company-wide always-on tier. A team can publish a domain skill after one peer approval and a CI check. The platform team reviews every change to core skills. An internal CLI, aifx, merges six layers of settings and writes config for each agent. Layers can add plugins but not remove earlier ones.

After release, OpenTelemetry records which skill version ran and whether the agent or the user chose it. Authors see cost, latency and error metrics, and the events carry no prompt text or file contents. The write-up is a short news summary, so the judging method and sample sizes are not detailed here.
