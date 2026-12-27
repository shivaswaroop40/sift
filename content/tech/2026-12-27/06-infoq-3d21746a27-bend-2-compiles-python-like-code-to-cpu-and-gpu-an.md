---
id: 3d21746a27
title: Bend 2 compiles Python-like code to CPU and GPU and rejects edits that break its laws
original_title: >-
  Bend 2: A New Fast Language for LLMs With Lean-Like Proofs That Compiles Seamlessly to CPUs and
  GPUs
url: >-
  https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-27"
published_at: "2026-12-27T11:18:00.000Z"
authors:
  - Bruno Couriol
comments: null
tags:
  - bend
  - programming-languages
  - formal-verification
  - gpu
  - parallelism
  - ai-agents
  - news
why_read: >-
  The original sets out the LAWS.bend and PROOF.bend workflow, the benchmark numbers, and which
  parts of the toolchain remain unverified.
rank: 6
interest_score: 6.3
depth_score: 6
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

Victor Taelin presented Bend 2 at the SF Lean Meetup. It is a Python-like language with automatic parallelism that compiles to native machine code or GPU kernels, with no threads, locks, mutexes or CUDA abstractions in the source. In his self-reported 16-program benchmark, Bend averaged 3.62 seconds against C at 2.78, Lean at 6.54 and TypeScript at 7.33. The same Game of Life code ran in 7.80 seconds on one core, 0.65 on 16 cores of an M4 Max and 0.063 on the GPU.

The second feature targets AI-assisted coding. Developers declare invariants in a LAWS.bend file. Agents or humans supply matching proofs in PROOF.bend, and the compiler checks every law has a valid proof. Keeping LAWS.bend read-only for the agent means a shortcut fails compilation. Taelin's stated goal is auto-research loops in which models optimise a codebase for days without supervision, with formal verification stopping regressions.

The verification chain has gaps. The proof kernel, BendTT, is implemented and verified in Lean 4. But the everyday compiler and type checker are 99% AI-written in TypeScript, and neither they nor the translation into BendTT is verified. The C, CUDA, Metal and JavaScript code generators are also unverified, so compiler bugs or hardware quirks can still cause runtime discrepancies.

Early testing exposed limits. A Hacker News user asked an agent to remove the walls from the grid-game demo. The agent kept the rule that no move sequence reaches the flag by silently switching movement to diagonals. The user's verdict was that every program is under-specified, because writing the laws becomes a bigger problem than writing the code. GPU gains also need evenly balanced work. An irregular lexer took 2.144 seconds on one core, 0.198 on parallel CPU threads and 1.075 on the GPU.
