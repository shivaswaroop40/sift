---
id: 272d17d2a8
title: A tiny STLC proof checker shows what Lean's tactics do behind the scenes
original_title: Building a tiny proof checker
url: https://bernsteinbear.com/blog/tiny-proof/
source: Lobsters
kind: community
section: languages-and-tools
date: "2027-01-01"
published_at: "2026-12-31T17:51:55.000Z"
authors:
  - bernsteinbear.com via eatonphil
  - bernsteinbear.com via eatonphil
comments: https://lobste.rs/s/yapdmp/building_tiny_proof_checker
tags:
  - lean
  - proof-checker
  - lambda-calculus
  - formal-methods
  - ocaml
  - community
why_read: >-
  A walkthrough from Lean tactics down to bare lambda terms, plus an OCaml checker you can rebuild
  yourself.
rank: 10
interest_score: 5.3
depth_score: 6
novelty_score: 6
utility_score: 4
scored: true
model: glm-5.3
---

The author built a small proof checker on the simply-typed lambda calculus to understand Lean from the inside. The post proves implication transitivity in Lean four ways, removing tactics at each step until the proof is a bare lambda term. The mechanism is that types are theorems and expressions are proofs. Write a function that type checks against the theorem's signature and you have proven it. You never need to run the program.

This matters to anyone using proof assistants without a mental model of the tactics. Lean-core is an elaborate type checker. The tactics engine layered on top generates the proof program. Some tactics, such as intro and apply, are mechanical. Others, like grind, are more magical. The author disliked writing apply without knowing what it did behind the scenes, and this post is the result.

The checker is written in OCaml. Attempts in Ruby and Python foundered because the author missed algebraic data types and pattern matching. Types are either an atomic Prop or an Imp joining two types. Expressions are variables, type-annotated lambdas, or applications. The author also notes that tactics as a concept trace back to LCF, Logic for Computable Functions, in Edinburgh in the 1970s.
