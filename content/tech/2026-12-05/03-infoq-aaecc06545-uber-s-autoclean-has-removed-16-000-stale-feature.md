---
id: aaecc06545
title: Uber's AutoClean has removed 16,000 stale feature flags and over a million lines of code
original_title: Uber Autoclean Removes 1 Million Lines of Stale Code and 16,000 Feature Flags
url: >-
  https://www.infoq.com/news/2026/12/uber-autoclean-flag-cleanup/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-05"
published_at: "2026-12-04T14:33:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - feature-flags
  - uber
  - ai-agents
  - refactoring
  - ci
  - code-review
  - news
why_read: >-
  Read the original for the division of labour between deterministic rewrites and agents, and the
  scoped fixers and validation checks that constrain automated code changes.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Uber has used AutoClean, an agentic system for removing stale feature flag code, to clear more than 16,000 flags and over 1 million lines across its monorepos. It pairs AI agents with deterministic code transformations, CI and independent validation. Changes then go to the owning team for human review.

The agent reads flag status from Uber's flag management system and edits code. It calls PolyglotPiranha, Uber's structural transformation engine, through the Model Context Protocol. Piranha handles boolean and conditional simplification deterministically. The model is mainly used to decide how a flag's permanent value propagates through callers, parameters and conditionals.

Failures in CI go to fixers with restricted scopes. A test fixer can edit tests but not production code, which stops an agent making a test pass by changing the behaviour it checks. Uber treats CI as the source of truth. Repairs repeat until the change passes or hits an attempt limit.

CI passing is not the last gate. CodeCourt runs separate reviewers for no additions, semantic preservation, no intent drift and no leftover agent artefacts. Any failure abandons the change. Uber says humans still decide whether a flag is ready for removal. The source gives no figures on failure rates or review burden.
