---
id: 12a720a1fe
title: Compile-time memory safety tool for C and C++ claims to block 21 of 21 CVEs
original_title: Memory safe C and C++, checked at compile time
url: https://safe-c-project.github.io/
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-13"
published_at: "2026-12-13T05:21:47.000Z"
authors:
  - rurban
comments: https://news.ycombinator.com/item?id=50873078
tags:
  - memory-safety
  - c
  - c-plus-plus
  - static-analysis
  - compilers
  - community
why_read: >-
  The project page details the checking rules, the adoption path for existing C and C++ codebases,
  and the evidence behind its safety claims.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

The Safe C project ships safec++ and safecc, compilers that accept a checkable subset of ISO C and C++ and reject unsafe constructs such as new and delete, pointer arithmetic, and dangling references. They can run as syntax-only checkers beside your existing toolchain, or as the compiler itself, adding runtime bounds checks where static proof fails. The project reports 0% to 9% runtime overhead for most ports.

For teams with large C and C++ codebases, this is a route to memory safety without a rewrite in another language. Most fixes are small rewrites into plain ISO C++, such as replacing a pointer plus length argument with std::span. Every error message names the safe alternative, and adoption is incremental, one file at a time or via __unsafe blocks for hot loops.

The evidence is self-reported. The project claims 46 of 46 rules proven sound in Lean, 8,330 NIST Juliet cases with none missed, 21 of 21 real CVEs blocked, and 23 libraries ported. It builds on Clang's lifetime analysis, -fbounds-safety, and ideas from Rust and Sean Baxter's Circle. The author is Chad Smith, an LLVM contributor and creator of gdbgui and pipx.
