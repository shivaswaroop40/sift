---
id: 9621bc27b7
title: Anthropic's policy-driven code review cut reverts by two-thirds as merges grew sevenfold
original_title: Anthropic Scales Code Review with Outcome-Driven Policies, Cutting Reverts by Two-Thirds
url: >-
  https://www.infoq.com/news/2026/12/ai-code-review/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-23"
published_at: "2026-12-22T14:14:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - anthropic
  - code-review
  - ai-agents
  - devops
  - pull-requests
  - news
why_read: >-
  The original post details the classifier design, the nested policy files and the startup refactor
  that let Anthropic merge most changes with one reviewer or none.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Anthropic rebuilt code review after weekly merged changes grew more than twelvefold, from 3099 in June 2026 to 38876 in November. The centrepiece is Claude Approvals, a deterministic policy engine now in beta, which evaluates defined checks and fine-grained classifiers on every pull request. Code review, security scans and risk classifiers route each change to zero, one, or two human reviewers. By early November, 96 per cent of changes across four repositories landed with one human or fewer, and roughly one third with zero.

The central finding is that an AI reviewer alone does not remove the bottleneck while a human must still approve every commit. A Harvard study of 655 firms found coding agents raised pull request volume while lengthening approval times, though 79 per cent already used AI review tools. Anthropic instead trained its Code Review agent on an evaluation dataset from 12 months of user-impacting outcomes, including production incidents, reverts and failed canary promotions. By the end of September 2026 it caught close to 80 per cent of historical incidents.

The outcome numbers cover June to October 2026. Reverts fell from 4.9 to 1.6 per 1000 merged changes while monthly merges climbed more than sevenfold, from 13362 to 100788. Median approval wait on claude.ai dropped from five hours to two, landing to production from 11 hours to four, and first push to production from 21 hours to eight.

Caveats remain. Claude Approvals and PR Steward, which handles merge conflicts and retries failing tests, are both in beta, and the tracking window ends before some changes began moving to another code host where Approvals does not yet run. Paths touching billing, user data, security, authentication, credentials and compliance still require human supervision. Adoption lagged at first because engineers kept requesting reviews to protect themselves. Availability for the Claude chat API rose from 99.76 to 99.988 per cent, though Anthropic cautions that many teams contributed.
