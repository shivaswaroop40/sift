---
id: 979921202c
title: >-
  OpenAI uses Codex agents to investigate ChatGPT performance regressions, with 70% of sampled root
  causes accurate
original_title: OpenAI Builds AI-Powered Performance Factory to Keep ChatGPT Running Fast
url: >-
  https://www.infoq.com/news/2026/12/openai-performance-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-08"
published_at: "2026-12-08T12:00:00.000Z"
authors:
  - Craig Risi
comments: null
tags:
  - openai
  - codex
  - performance-engineering
  - observability
  - ai-agents
  - devops
  - news
why_read: >-
  The original describes the workflow design, the separation of investigation from review, and how
  OpenAI evaluates the agents, which is useful if you are considering automating incident
  investigation.
rank: 12
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

OpenAI has built an internal system called the Performance Factory, which uses Codex agents to investigate performance regressions in ChatGPT. In just over three months it has tracked more than 1,700 investigations and identified over 600 root causes. Alerts start cloud-based agent sessions that examine metrics, deployments and feature flags, trace suspect changes, and can propose a fix as a pull request.

The design is a task service, a dispatch loop, cloud Codex execution and event subscriptions. Engineers define workflows in configuration files and Markdown, including task states and where a human must step in. Agents run with scoped service identities. Work pauses for code review, CI or deployment, then resumes. A second agent checks recovery after deployment, and if the baseline is not restored the task returns to investigation.

Reliability is the main caveat. Early agents gave plausible explanations without establishing causality. OpenAI added adversarial review, where a separate Codex session challenges the diagnosis and the proposed fix. In a manual review of 100 root-cause suggestions, 70% were accurate. The other 30% needed refinement or had not fully established causality.

Engineers still review and decide what gets merged and deployed, partly because fixes can trade one property for another, such as caching at the cost of data freshness. OpenAI tests agent changes against historical incidents and is building checks to catch failures in the agents' own tooling. The source gives no figures for time saved or fix quality.
