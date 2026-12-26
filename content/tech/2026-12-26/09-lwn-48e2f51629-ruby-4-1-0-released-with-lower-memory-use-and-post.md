---
id: 48e2f51629
title: Ruby 4.1.0 released with lower memory use and post-quantum crypto support
original_title: Ruby 4.1 released
url: https://lwn.net/Articles/1116502/
source: LWN
kind: news
section: languages-and-tools
date: "2026-12-26"
published_at: "2026-12-25T17:25:31.000Z"
authors:
  - jzb
comments: null
tags:
  - ruby
  - release
  - zjit
  - post-quantum
  - memory
  - news
why_read: The original links to the NEWS file with the full change list for Ruby 4.1.0.
rank: 9
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

The Ruby project has shipped its annual Christmas release. Version 4.1.0 is now available. The headline changes are reduced memory usage, support for post-quantum cryptography, better parallel execution, and performance improvements for ZJIT. ZJIT is the just-in-time compiler introduced in Ruby 4.0 as the next generation of YJIT. The project points readers to the NEWS file for full details.

For anyone running Ruby services, the memory reduction and the parallel execution work bear directly on hosting cost and throughput. The post-quantum cryptography support is an early move toward crypto agility, which platform teams will need to plan over the coming years. The ZJIT gains matter most to shops that already run Ruby under a JIT compiler or have benchmarked YJIT.

The announcement itself is brief. It gives no figures for the memory savings, the parallel execution changes, or the ZJIT speedups. Treat those claims as unquantified until you check the NEWS file or benchmark the release on your own workloads.
