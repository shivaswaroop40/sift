---
id: 48d7769183
title: Amazon's Kiro Crew details five-stage controls behind 1,000 merged PRs a week
original_title: Kiro Crew Keeps a Software Factory Stable at 1,000 PRs a Week
url: >-
  https://www.infoq.com/news/2026/12/kiro-crew-software-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-21"
published_at: "2026-12-21T09:00:00.000Z"
authors:
  - Matt Saunders
comments: null
tags:
  - agentic-coding
  - code-review
  - ci
  - devops
  - automation
  - news
why_read: >-
  You get the full five-stage control model, the failure modes that forced each change, and the
  published workflows and review prompts.
rank: 6
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

The three engineers behind Kiro Crew, Amazon's open-source coding agent workspace, have published a follow-up to their claim of merging 1,000 pull requests in seven days. The post, dated 26 October, describes the controls behind that volume, more than 120 merges a day, each through CI and review. The team spends about 20 per cent of its time on automation infrastructure and has pushed test coverage above 90 per cent.

The central reframe is where confidence comes from. A human cannot read every change an agent writes, so the pipeline tests all of them. Manual review of every change lasted less than a day. Comments are now tiered by severity, with blocking findings fixed in the same pull request. Reviewers are split by role and by model family, because a model reviewing its own family's code shares its blind spots. More than 80 checks roll into a single PR Readiness verdict, and simple-tier pull requests merge automatically.

Two failure modes needed specific countermeasures. A ten-line fix could grow into a small subsystem over five rounds of edge-case findings, so retrospectives now recommend a stop, a revert or a simpler approach, and a conductor agent makes the first call on strategy changes. One round of security tightening broke ordinary tasks inside the agent sandbox. The rule since is to fix the user-reachable problem with the smallest code change possible.

After merge, release gates run agentic tests in which an agent test-drives core flows in the real application, backed by hourly compliance checks, daily security scans and an always-on bot probing the guardrails. Other teams are converging on similar patterns, from Claude Code's three-round review cap to Netflix's verified-blockers-only review agent. The workflows, review prompts and the prepare-pr skill are published in the Kiro Crew repository.
