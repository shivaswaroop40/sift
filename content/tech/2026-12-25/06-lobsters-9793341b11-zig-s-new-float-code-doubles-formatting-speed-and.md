---
id: 9793341b11
title: Zig's new float code doubles formatting speed and cuts f128 parsing from 1.1ms to 120ns
original_title: New Floating Point Parsing/Formatting Implementation
url: https://ziglang.org/devlog/2026/?2026-12-24#2026-12-24
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-25"
published_at: "2026-12-24T23:47:34.000Z"
authors:
  - ziglang.org via FedericoSchonborn
  - ziglang.org via FedericoSchonborn
comments: https://lobste.rs/s/qigwbm/new_floating_point_parsing_formatting
tags:
  - zig
  - floating-point
  - parsing
  - performance
  - standard-library
  - community
why_read: >-
  The devlog entry gives the full benchmark figures, the edge-case fixes and the design details,
  plus pointers to Russ Cox's articles.
rank: 6
interest_score: 5.3
depth_score: 6
novelty_score: 6
utility_score: 4
scored: true
model: glm-5.3
---

Marc Tiehuis has upstreamed a new floating-point parsing and formatting implementation, called fp, into the Zig standard library. It replaces ryu for formatting and eisel-lemire for parsing, and builds on Russ Cox's articles on the fundamentals. The change is mostly backwards-compatible. Benchmarks show formatting at 14.49ns against the old 28.64ns, roughly twice as fast, and parsing at 16.50ns against 19.09ns. Binary size drops from 30.4KiB to 10.6KiB in the small configuration.

The bigger wins are in edge cases. Parsing f80 and f128 values no longer always takes the slow big integer fallback path, so an f128 parse that previously took 1,117,267.61ns now takes 120.47ns. Full precision output is supported at any requested precision, so printing the f64 123.1 with 50 digits yields the exact value 123.09999999999999431565811391919851303100585937500000 instead of padded zeros. Rounding in several edge cases is also improved. The previous results were typically still round-trippable but less correct.

Most of the effort went into surrounding machinery rather than the core algorithm. Supporting types larger than f64 required table compaction, cutting the tables from a naive 320KiB to 8.9KiB. When a value falls directly between a midpoint and the result is ambiguous, parsing takes a slower fallback that avoids dynamic memory allocation. A separate method computes exact digits for values beyond fp's 18-digit precision for f64.
