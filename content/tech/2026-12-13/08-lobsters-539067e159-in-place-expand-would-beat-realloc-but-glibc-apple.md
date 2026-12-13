---
id: "539067e159"
title: In-place expand would beat realloc, but glibc, Apple and Rust lack it
original_title: We can do better than realloc
url: https://belkadan.com/blog/2026/12/realloc/
source: Lobsters
kind: community
section: systems
date: "2026-12-13"
published_at: "2026-12-12T19:18:59.000Z"
authors:
  - belkadan.com via carlana
  - belkadan.com via carlana
comments: https://lobste.rs/s/6cvngk/we_can_do_better_than_realloc
tags:
  - realloc
  - memory-allocation
  - allocator-api
  - rust
  - llvm
  - community
why_read: >-
  You get the concrete argument for expand over realloc, plus a survey of which allocators and
  standards actually expose it.
rank: 8
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Jordan Rose argues that realloc's design is wrong because it bakes malloc, memcpy and free into its semantics, when the only valuable part is the occasional in-place expansion. An expand API that only attempts in-place growth and reports failure would serve better. Growing a hashtable shows why. The memcpy in realloc's slow path is wasted work, since entries must be rehashed for the new table size anyway, and with expand you can rehash in place.

There is also a correctness argument. In-place expansion keeps objects at the same address, so pointers to them stay valid. A rope can add a new link when extension fails instead of rebuilding one. And a C++ vector of types that are non-trivial to move, such as self-referential objects, cannot use realloc at all. Expand would keep the fast path available for those cases.

The idea is not new but adoption is patchy. Windows has _expand, mimalloc has mi_expand, jemalloc has xallocx and Zig has Allocator.resize. glibc and Apple ship nothing. A 2004 proposal never reached the C standard, POSIX has no common interface for it, and Rust's recently stabilized Allocator API omits it, though it may be added later.

Rust's holdup is LLVM. In-place growth without invalidating existing pointers needs compiler support that, in the Rust developers' words, may not happen in the near future. The author notes the API can ship with a trivial default that always fails, and asks whether Clang handles C code using expand correctly today.
