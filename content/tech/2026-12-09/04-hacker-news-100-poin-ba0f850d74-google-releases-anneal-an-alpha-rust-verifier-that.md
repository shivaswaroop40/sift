---
id: ba0f850d74
title: Google releases Anneal, an alpha Rust verifier that checks unsafe code in Lean 4
original_title: Anneal – Formal verification for Rust programs in Lean 4
url: https://github.com/google/anneal
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-09"
published_at: "2026-12-09T03:30:24.000Z"
authors:
  - droidjj
comments: https://news.ycombinator.com/item?id=50818064
tags:
  - rust
  - formal-verification
  - lean-4
  - unsafe-rust
  - google
  - miri
  - community
why_read: >-
  The README sets out the TCB layout, the trust arguments and the alpha limits in enough detail to
  judge whether this approach to verifying unsafe Rust is credible.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Anneal is a formal verifier for Rust, published under Google's GitHub organisation. You supply a program, a specification and a proof. Anneal checks them against each other and produces a receipt listing what is proven, what is assumed and what is not correct. It runs as `cargo anneal verify`, and its stated goal is to cover unsafe Rust and properties beyond memory safety.

The project's argument is that safe Rust gives every type-safe value a legal meaning, while unsafe functions such as `unchecked_div_exact` do not. The type system cannot say that `rhs != 0` and `self % rhs == 0`. Anneal lets you state those contracts as formal specifications and have them machine-checked, rather than relying on human review of safety comments.

On trust, the design separates finding a proof from checking it. Obligations are stated in Lean 4, whose small kernel checks proof terms. A trusted computing base under `trusted/` has four parts: MIR capture, boundary auditing, receipt integrity and a mechanised MIR semantics. The semantics is checked against lean-miri and MiniRust, and by differential testing and fuzzing against rustc and Miri.

The README is candid about maturity. It calls Anneal alpha quality and says it is not yet a trustworthy oracle for correctness, only a useful oracle for bugginess. Automated reporting of the full review surface is still in progress. FFI and inline assembly sit outside the model and must be axiomatised.
