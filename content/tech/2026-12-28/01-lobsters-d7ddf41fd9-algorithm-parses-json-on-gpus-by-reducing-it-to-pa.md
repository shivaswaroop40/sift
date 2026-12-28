---
id: d7ddf41fd9
title: Algorithm parses JSON on GPUs by reducing it to parallel prefix scans
original_title: "JSON Huang: an algorithm for parsing JSON on GPUs. Maps, monoids, and prefix scans"
url: https://chunkofcoal.com/posts/gpu-json/
source: Lobsters
kind: community
section: papers
date: "2026-12-28"
published_at: "2026-12-27T16:49:14.000Z"
authors:
  - chunkofcoal.com by matthewkim
  - chunkofcoal.com by matthewkim
comments: https://lobste.rs/s/jrqr4r/json_huang_algorithm_for_parsing_json_on
tags:
  - json
  - gpu
  - parsing
  - prefix-scan
  - parallelism
  - rust
  - community
why_read: >-
  The original walks through SIMT execution, prefix scans and Brent-Kung with worked examples you
  can reuse on other sequential-looking problems.
rank: 1
interest_score: 7
depth_score: 8
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

A blog series introduces JSON Huang, an algorithm for parsing JSON entirely on a GPU. It turns a byte sequence into a tape, a flat array of tokens, in six steps: flag bytes inside strings, find token boundaries, compute nesting depth, locate each token's enclosing bracket or brace, assemble the tape, then verify the result against the RFC 8259 grammar. Each thread starts on one byte and later moves to one token.

The hard part is that parsing looks sequential. In a document like ["hello, world", 28], both commas look identical to a thread, yet only one separates values, so each thread must know whether it sits inside a string. The post shows how to express this with parallel primitives, chiefly the prefix scan. Brent-Kung runs in O(n) total work and O(log n) parallel depth, and generalises to any associative operation, not just addition.

No benchmarks appear yet. The author is working locally to beat simdjson on throughput and energy efficiency, guided by per-stage GPU profiling, and plans to publish those numbers in later posts. For now the performance claim rests on the algorithm's structure rather than measurement. The implementation uses pleasant, a Rust library the author is building to bring iterator ergonomics to GPU programming.
