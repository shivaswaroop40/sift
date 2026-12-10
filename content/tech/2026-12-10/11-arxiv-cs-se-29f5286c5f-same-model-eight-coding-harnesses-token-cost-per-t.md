---
id: 29f5286c5f
title: "Same model, eight coding harnesses: token cost per task varies nearly threefold"
original_title: "MiniMax Code: Harness Engineering for Agent Efficiency"
url: https://arxiv.org/abs/2612.13801
source: arXiv cs.SE
kind: paper
section: papers
date: "2026-12-10"
published_at: "2026-12-10T05:00:00.000Z"
authors:
  - MiniMax Code
  - ":"
  - Bowen Mao
  - Canyu Cai
  - Chenhao Zhang
  - Chunfu Zhou
comments: null
tags:
  - coding-agents
  - harness
  - token-cost
  - benchmarks
  - open-source
  - llm-efficiency
  - paper
why_read: >-
  Read the original for the harness comparison method, the token breakdown across the eight tools,
  and how the authors define their quality gate and attention cost.
rank: 11
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

A paper from MiniMax ran its M4 checkpoint through eight mainstream coding harnesses on 230 tasks. Top scores converged, but per-task token cost differed by nearly a factor of three. The authors use this to argue that the harness is not a thin wrapper around the model.

They frame efficiency as accepted work per unit of scarce resource, under a non-inferiority quality gate. They split it into three layers: token efficiency (avoiding quadratic context re-reading), attention efficiency (less multi-window supervision, via asymmetric model coordination), and leverage efficiency (reusable skills, plugins and Mini Apps).

Their own harness, MiniMax Code, is reported to match Claude Code's quality with 57% fewer tokens, and no harness scored higher on fewer tokens. It is released under the MIT licence. This is an abstract from the vendor of the harness, so the comparison deserves independent checking.
