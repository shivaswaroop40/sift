---
id: 6b3491f7b6
title: Reads of shared memory slow private atomics unless 32 KiB apart on Apple M5 Pro
original_title: Spooky False Sharing at a Distance
url: https://orlp.net/blog/spooky-false-sharing/
source: Lobsters
kind: community
section: systems
date: "2026-12-28"
published_at: "2026-12-27T17:05:54.000Z"
authors:
  - orlp.net via fanf
  - orlp.net via fanf
comments: https://lobste.rs/s/nqpiju/spooky_false_sharing_at_distance
tags:
  - false-sharing
  - concurrency
  - atomics
  - cache
  - apple-silicon
  - community
why_read: >-
  You get the benchmark code, the raw numbers, and an open question about prefetcher behaviour on
  Apple silicon.
rank: 3
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A benchmark on an Apple M5 Pro found that reads of shared memory can slow atomic writes in private memory by up to 3-4x. Each thread read a random byte from a 256 KiB shared region and did an atomic swap in its own 256-byte block. Without the reads, 18 threads showed no contention. With them, slowdowns persisted until the private region sat 32 KiB away, with transition points near 4.5 KiB and 32 KiB.

This undercuts the usual rule of thumb. The author's own experiments show one cache line of separation suffices between cores sharing an L2, and two between cores that do not. Clang defines std::hardware_destructive_interference_size as 256 bytes on this machine. If shared reads can induce contention at 32 KiB, cache-line padding in concurrent data structures may not always be enough.

The author has no explanation and invites ideas. The only guess offered is the prefetcher, despite the fairly random access pattern. A separate transition occurs between six and seven threads. The M5 Pro has six super cores and twelve performance cores in three clusters of six, each sharing an L2, so a seventh thread forces cross-cluster traffic. macOS uses 16 KiB pages, so 32 KiB spans more than a page.
