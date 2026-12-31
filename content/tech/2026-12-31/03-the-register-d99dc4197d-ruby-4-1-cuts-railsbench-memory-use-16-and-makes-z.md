---
id: d99dc4197d
title: Ruby 4.1 cuts railsbench memory use 16% and makes ZJIT production-ready
original_title: Ruby 4.1.0 addresses the RAMpocalypse
url: https://www.theregister.com/devops/2026/12/31/ruby-410-addresses-the-rampocalypse/5318658
source: The Register
kind: news
section: languages-and-tools
date: "2026-12-31"
published_at: "2026-12-31T12:30:00.000Z"
authors:
  - Joab Jackson
comments: null
tags:
  - ruby
  - memory
  - jit
  - garbage-collection
  - ractors
  - post-quantum
  - news
why_read: >-
  The release notes and Zhu's post give the slot-size mechanics, the ZJIT versus YJIT benchmark
  split, and the per-Ractor garbage collection design.
rank: 3
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Ruby 4.1.0 cuts memory use by 16% on railsbench compared with Ruby 4.0, a lower footprint than any previous release evaluated. The gain comes from finer object allocation. Ruby previously offered five slot sizes, from 40 to 640 bytes. It now offers twelve, from 32 to 1,024 bytes on 64-bit platforms. Small hashes also shrank. Hashes with eight or fewer elements were always 160 bytes; a two-element hash can now be 64 bytes.

The timing is deliberate. Core committer Peter Zhu, a Shopify staff engineer, notes that memory prices have risen sharply since the AI boom began around the end of 2025. Ruby on Rails runs on at least 486,201 live websites according to BuiltWith, so per-process savings compound across large fleets.

ZJIT, the method-based JIT introduced in Ruby 4.0, is now production-ready alongside YJIT. It wins on 30 of 49 rubybench runs, but is 3% slower on average across the 16 benchmarks closest to real applications. The documentation advises testing both compilers on actual workloads before choosing.

The garbage collector now runs per Ractor, with each worker collecting its own heap on its own thread without stopping the others. Ractors parse JSON 8.6 times faster than Ruby 4.0 workers, though the concurrency model remains experimental, with production readiness hoped for in 4.2. Built against OpenSSL 3.5 or later, the standard libraries and bundled gems support ML-KEM, ML-DSA and SLH-DSA.
