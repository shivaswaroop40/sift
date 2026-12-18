---
id: f823a7c179
title: AI agents write first machine-code security proofs for Signal's libsignal
original_title: Formally Verifying Signal's Security at the Machine-Code Level
url: https://arxiv.org/abs/2612.26424
source: Hacker News (100+ points)
kind: community
section: papers
date: "2026-12-18"
published_at: "2026-12-18T02:53:49.000Z"
authors:
  - matt_d
comments: https://news.ycombinator.com/item?id=50946331
tags:
  - formal-verification
  - signal
  - lean
  - machine-code
  - ai-agents
  - cryptography
  - community
why_read: >-
  The paper details how humans and AI agents split specification and proof work, and what it took to
  verify a deployed cryptographic library down to Arm machine code.
rank: 9
interest_score: 6.7
depth_score: 8
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

A paper by Swarat Chaudhuri and eight co-authors presents AlphaProof Code, a framework in which humans and AI agents jointly write specifications in the Lean proof assistant and autonomous agents write the machine-checked proofs. The team used it to verify key security properties of the compiled machine code of libsignal, the reference implementation of the Signal messaging protocol. The proofs span about 4.0 million lines of Lean. They rest on roughly 15,000 lines of human-vetted, Signal-specific specifications and a reusable 15,000-line formalization of Arm machine-code semantics.

The paper claims these are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation. Formal verification has historically been hard to scale to real-world software, and verified cryptographic work usually stops at source level or requires modified code. Proving properties of the shipped Arm binary closes the gap between what is proved and what actually runs on devices.

The guarantee depends on the specifications rather than the proofs. The 15,000 lines of Signal-specific properties were human-vetted, and the abstract does not say which properties were selected or how much of libsignal they cover. The 4 million lines of Lean were agent-written, so trust rests on Lean's proof checking plus the vetting of the specs.
