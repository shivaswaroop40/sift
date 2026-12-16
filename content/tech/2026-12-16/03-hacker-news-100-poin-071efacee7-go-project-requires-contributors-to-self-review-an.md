---
id: 071efacee7
title: Go project requires contributors to self-review and stand by LLM-generated code
original_title: Go Contributions in the LLM Era
url: https://go.dev/blog/llm-era
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-16"
published_at: "2026-12-15T14:53:47.000Z"
authors:
  - technics256
comments: https://news.ycombinator.com/item?id=50905666
tags:
  - golang
  - llms
  - open-source
  - code-review
  - maintainers
  - community
why_read: >-
  The original spells out Go's contributor policy in full and gives the project's own numbers on how
  LLM output has changed its review workload.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

The Go team now expects contributors to self-review and fully understand any contribution, whether code, commit message, documentation or bug report, before asking maintainers to review it. Accountability rests with people, not AI tools. The trigger is a surge in machine-generated work. Total change lists, Go's equivalent of pull requests, more than doubled in the past three months year on year. Casual contributions tripled while their landing rate halved to 30%.

The post frames this as a general problem, not a Go-specific one. Open source projects everywhere face a growing imbalance between contributors and maintainers. The team argues the value of a contribution has shifted from the what, which anyone can now generate, to the why, so judgment matters more than ever. If you maintain or review open-source code, expect similar expectations to spread.

The argument distinguishes vibe-coded apps, where black-box testing may be enough, from foundational software such as operating systems, compilers and databases, where bugs carry real risk and maintainability needs deliberate design. The team also warns that sending unreviewed machine output to maintainers breaks the mutual respect open source relies on, and that engineers who stop writing and reviewing code never build the judgment a large codebase demands.
