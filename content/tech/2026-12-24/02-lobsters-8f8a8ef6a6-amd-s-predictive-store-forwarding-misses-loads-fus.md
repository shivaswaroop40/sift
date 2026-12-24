---
id: 8f8a8ef6a6
title: AMD's predictive store forwarding misses loads fused with calculations
original_title: Predictive store forwarding on Zen 3
url: https://hexrat.cc/pages/blog/2026_12_23
source: Lobsters
kind: community
section: systems
date: "2026-12-24"
published_at: "2026-12-23T14:20:08.000Z"
authors:
  - hexrat.cc by hexrat
  - hexrat.cc by hexrat
comments: https://lobste.rs/s/wpz5w2/predictive_store_forwarding_on_zen_3
tags:
  - amd
  - zen-3
  - store-forwarding
  - microarchitecture
  - compilers
  - performance
  - community
why_read: >-
  The original walks through the perf counters, the address-delay experiment and the macro op tests
  that isolate why fused loads miss the predictor.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Store-to-load forwarding costs about 7 cycles when a CPU pulls a value from the store queue. Zen 3 can skip that wait. After seeing the same store and load pair four times, it forwards the value without waiting for the addresses and rechecks later. On a Threadripper PRO 5995WX, a volatile counter loop runs at 1 cycle per iteration with a mov load and 8 with a movsxd. With prediction on, chains of dependent adds before the store changed nothing, so the load does not wait for the address.

The cause appears to be the macro op. Zen 3 decodes movsxd as one macro op that loads and sign-extends together, and a load sharing its macro op with a calculation does not get predicted. Adding a second register to the address forces a split, dropping the loop from 8 cycles to 2, even though AMD's guide tells compilers to avoid two-register addresses. The author found nothing about the fusion rule in AMD's documentation. Only 32 and 64-bit integer loads qualify; char, short and float never did.

Applying this to rat, a small C compiler, took a benchmark from 20 seconds to 6, matching gcc. The change loads with mov and extends the value only where needed. In a random number generator, the state must be reloaded each iteration because out may alias it. gcc folds that load into the imul and takes 11.7 cycles per iteration; rat's separate mov and imul take 4.0, almost three times faster.

The effect is narrow. Splitting movsxd loads in gcc and clang assembly for SQLite and zlib changed runtime by less than 1% on average. The benefit appears only in loops that keep waiting for a value just stored. A reverse engineering study found the predictor holds 12 pairs; the author measures 24 with the core's second thread idle. Linux can also disable the prediction per process through the speculative store bypass switch used against Spectre v4.
