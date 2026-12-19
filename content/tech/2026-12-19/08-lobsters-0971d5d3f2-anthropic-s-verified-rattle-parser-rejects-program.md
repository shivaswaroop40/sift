---
id: 0971d5d3f2
title: Anthropic's verified Rattle parser rejects programs its authors meant to accept
original_title: Three bugs in Anthropic's verified Rattle parser
url: https://modulovalue.com/blog/bugs-in-a-verified-parser/
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-19"
published_at: "2026-12-18T23:19:45.000Z"
authors:
  - modulovalue.com by modulovalue
  - modulovalue.com by modulovalue
comments: https://lobste.rs/s/22yiyc/three_bugs_anthropic_s_verified_rattle
tags:
  - rattle
  - formal-verification
  - parsing
  - grammar
  - anthropic
  - programming-languages
  - community
why_read: >-
  The post shows each rejected program beside an accepted control and explains the grammar rule
  behind every failure.
rank: 8
interest_score: 6.3
depth_score: 7
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

A blogger found three bugs in Rattle, Anthropic's new Rust-like language, released as a research preview alongside the AnTT proof assistant. The parser is formally verified, yet it rejects programs nobody meant to reject. A hint such as #[allow(unreachable_patterns)] before a char literal in a match arm fails, while the same hint before a number passes. A trait whose last bound is named spec fails, and a target clause for "x86-64-v3" after an impl Copy return type fails too.

The proofs hold. The parser is proved to agree with its specification, a grammar written as an executable program, and that specification says something slightly different from what its authors meant. Formally the rejected programs are not Rattle at all, but the author calls them bugs because nobody meant for a hint to break a match. Verification proves conformance to a spec, not that the spec captures intent. Similar specification bugs have shown up in Dart's parser and in drift's SQLite parser.

Each bug has a concrete cause. The hint check inspects the token after the closing bracket and refuses string, char and byte literals there. The parser stops at contract keywords such as spec when a brace follows a list of bounds, even where no clause can stand. Any for after bounds is read as a higher-ranked bound, so checking for the < that follows would fix the target clause case.
