---
id: 7014803a00
title: Lean-checked Riemann Hypothesis proof claimed after six-week sprint with Claude
original_title: "Check the Unprovable: AI and the Lean Theorem Prover Are Transforming Critical Code Verification"
url: >-
  https://www.infoq.com/news/2026/12/lean-code-verification/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: papers
date: "2026-12-28"
published_at: "2026-12-28T06:06:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - lean
  - formal-verification
  - theorem-proving
  - riemann-hypothesis
  - claude
  - ai-code-generation
  - news
why_read: >-
  The original details the proof's release structure, how Lean's kernel works, and which AWS, Rust
  and Signal projects now use formal verification.
rank: 5
interest_score: 6.7
depth_score: 6
novelty_score: 9
utility_score: 5
scored: true
model: glm-5.3
---

Levent Alpöge, who had pursued the Riemann Hypothesis since his student days, guided Anthropic's Claude through a six-week sprint, starting from a simplified "toy" version of his ideas. The sprint produced a formal proof of the Riemann Hypothesis and the Generalised Riemann Hypothesis, checked by the Lean theorem prover. He released it as a 14-part machine-checkable Lean archive, with a four-page remark and a 20-step timeline running from October 6 to November 16, 2026. He expects the Extended Riemann Hypothesis to follow with more time.

The relevance for engineers is the workflow, not the mathematics. Lean is a functional language with a dependent type system that compiles to native code, and a minimal trusted kernel checks every proof step at compile time. It catches out-of-bounds array accesses, off-by-one errors and non-terminating loops before code compiles, and one proof covers every possible input rather than only the test cases an engineer remembers to write. Paired with an AI assistant, it flags subtle mistakes immediately rather than leaving them for manual review.

AWS already uses Lean to verify Cedar, its open-source authorisation policy language, and in December 2026 announced Project C2 and Greenlight to bring continuous, compiler-level verification to cloud operations and infrastructure management. Aeneas verifies Rust programs through Rust's type system without direct memory reasoning. Max Tegmark reported Signal Shot, an effort to verify the Signal messaging platform, at 80% completion. Hugging Face added native Lean support in December 2026, and Tau Ceti checks AI contributors against Lean's kernel atop Mathlib.

Alpöge released the argument before mastering the surrounding mathematics, including higher-rank automorphic forms, and expects the lengthy proof to be simplified quickly once others inspect it. A compiled proof confirms logical validity only. It does not confirm that the specification matches real-world intent, or that the result is easy to maintain. His earlier prose attempt produced a 250,000-plus-page manuscript of "slop" whose first theorem noted that the reals are totally ordered.
