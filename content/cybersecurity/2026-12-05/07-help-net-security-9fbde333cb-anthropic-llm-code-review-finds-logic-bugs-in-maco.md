---
id: 9fbde333cb
title: Anthropic LLM code review finds logic bugs in macOS, Linux eBPF, Rust and Caliptra
original_title: Anthropic’s AI bug tests uncover previously undisclosed flaws in macOS, Linux and Rust
url: https://www.helpnetsecurity.com/2026/12/04/anthropic-software-logic-bug-detection/
source: Help Net Security
kind: news
section: papers
date: "2026-12-05"
published_at: "2026-12-04T09:17:04.000Z"
authors:
  - Anamarija Pogorelec
comments: null
tags:
  - llm
  - bug-hunting
  - code-review
  - ebpf
  - rust
  - macos
  - news
why_read: >-
  The original gives the per-method and per-model results, the contamination checks and the details
  of the Caliptra, macOS, Rust and eBPF findings.
rank: 7
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Anthropic tested four ways of using LLMs to find logic bugs. On a benchmark of 21 disclosed bugs in SQLite, image-png, zstd and Brotli, agentic code review rediscovered 11 when given only source code. Informal correctness proofs found eight. LLM-assisted fuzzing and LLM-driven symbolic execution found none in the blind setting.

When researchers supplied the violated invariant, informal correctness proofs found all 21 bugs and agentic code review found 20. Results varied sharply by model. In blind code review, Sonnet 4.5 found one bug, Opus 4.5 found five and Mythos 5.2 found 15. The team also ran a recall test to check for training-data contamination.

Separate runs found undisclosed flaws. A Caliptra firmware update flaw could let the root of trust run unverified firmware. A macOS flaw let a local user take ownership of files outside System Integrity Protection and gain root. Both were patched. Proofs also found dozens of Rust compiler type-safety issues and over 100 Linux eBPF verifier bugs.

One Rust finding showed safe code that accessed freed memory, with a patch in progress at publication. The benchmark runs also surfaced 316 other bugs in older project versions. Anthropic said 189 were fixed or known, and it is reporting the other 127. An LLM judge verified and deduplicated findings.
