---
id: b2aaa7e356
title: Anthropic releases Rattle, a Rust-like language that proves code down to x86 bytes
original_title: Anthropic releases Rattle, a Rust-like language, for when AI writes most code
url: https://www.helpnetsecurity.com/2026/12/21/anthropic-rattle-language-available/
source: Help Net Security
kind: news
section: papers
date: "2026-12-21"
published_at: "2026-12-20T23:12:25.000Z"
authors:
  - Anamarija Pogorelec
comments: null
tags:
  - formal-verification
  - rattle
  - anthropic
  - ai-code-generation
  - x86
  - news
why_read: >-
  Read the original for the contract mechanism, the zlib and ray tracer benchmarks, and the full
  list of trusted components.
rank: 8
interest_score: 6
depth_score: 6
novelty_score: 8
utility_score: 4
scored: true
model: glm-5.3
---

Anthropic has released Rattle, a Rust-like language whose correctness proofs reach the bytes of its compiled x86 executable. The GitHub research preview ships with AnTT, a proof assistant, and a formal x86 model that boots Linux from reset to a shell on four processors. Functions carry requires and ensures contracts, which the compiler turns into proof obligations over MIR, and each verified backend must prove it preserves the program's meaning. Anthropic warns the tool should not be used for deployment or verification of untrusted code.

Anthropic argues formal verification becomes critical for secure software once language models write most code, and designed Rattle to scale with AI capability, with smarter models writing proofs for larger programs. The engineering targets are concrete. Debug builds aim for ten times Rust's speed, and incremental mode targets under 100 milliseconds from edit to binary. A verified zlib decompresses whole files about 1.5 times as fast as libdeflate, the fastest unverified library in Anthropic's preliminary benchmark, with proofs reaching the inline AVX-512 assembly.

Proofs end at a model of the x86 processor and Linux kernel that Anthropic has tested but not proved, and nothing checks those assumptions at run time. AnTT is unverified, and the rattle executable statically links AnTT and musl, so compiler theorems do not strictly carry to the running binary. The checker does not defend against hostile build files or forged caches. Calls into C take their declared contract as an axiom, with no theorem covering the result.

Several security properties stay out of reach. Rattle cannot reason about timing or side channels, so constant-time cryptographic code cannot be proved. It proves that a program finishes but not liveness, and a verified program can still abort when stack or heap runs short. Scope is narrow. Rattle targets x86-64 Linux without glibc, covers a single userspace process, and expects a Bazel monorepo with no package registry.
