---
id: c175c356d7
title: Cross-provider study finds coding agent cost comparisons hinge on cache accounting and run order
original_title: >-
  Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code
  Mode
url: https://arxiv.org/abs/2612.15434
source: arXiv cs.SE
kind: paper
section: ai-and-ml
date: "2026-12-10"
published_at: "2026-12-10T05:00:00.000Z"
authors:
  - Max Reischl
  - Alexander Feurer
comments: null
tags:
  - coding-agents
  - benchmarking
  - llm-costs
  - prompt-caching
  - tool-calling
  - methodology
  - paper
why_read: >-
  You get a concrete checklist for metering agent cost properly, with numbers showing how cache
  setup and run order can flip the conclusion of a benchmark.
rank: 4
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers compared code mode (programmatic tool calling) with native tool calling across six models from five providers, on two task suites and 8,520 planned cells. Every request went through a gateway that logged each provider's usage and cache accounting. On the second suite, code mode was cheaper per task for DeepSeek (-21.8%) and gpt-6-luna (-16.6%). Neither saving appeared on the first suite.

The paper lists six measurement pitfalls. Pricing tokens without cache accounting reverses the sign of the code-mode effect for three of six models. Moving the cache breakpoint made the same matrix 3.4 times cheaper. Execution order changed one configuration's cost by 1.75 to 3.82 times, depending on its slot.

Missing accounting also bit the authors. One compatibility endpoint returned 128.1M input tokens with no cache split, and their own cost tool over-reported spend. Cost per task can also mislead. One model looked 54% dearer per task but 101% dearer per solved task, because it solved 46 of 62 tasks against 60.

The replication caveat matters. Two interleaved collections of identical requests differed by 5.3%, and the pre-registered replication on a second suite failed for all four providers. The headline savings are therefore narrow and suite-dependent. The authors release the gateway, logs and analysis code, plus a checklist.
