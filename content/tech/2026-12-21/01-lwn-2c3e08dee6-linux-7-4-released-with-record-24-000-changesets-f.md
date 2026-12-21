---
id: 2c3e08dee6
title: Linux 7.4 released with record 24,000 changesets from 3,500 contributors
original_title: The 7.4 kernel has been released
url: https://lwn.net/Articles/1115143/
source: LWN
kind: news
section: infrastructure
date: "2026-12-21"
published_at: "2026-12-20T21:16:49.000Z"
authors:
  - corbet
comments: null
tags:
  - linux-kernel
  - sched-ext
  - bpf
  - congestion-control
  - lts
  - news
why_read: >-
  You get links to LWN's two-part merge-window summaries and the KernelNewbies 7.4 page, plus the
  comment thread on the LTS pick.
rank: 1
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Linus has released the 7.4 kernel. He called the final week pretty big, capping off a big release. The numbers set records. Nearly 24,000 non-merge changesets came from nearly 3,500 contributors, and more than 1,000 of those were first-time contributors. The release also adds a couple of new close_range() options and a vast number of fixes.

The changes most relevant to platform work sit in scheduling and networking. Lazy preemption and proxy execution arrive in sched-ext schedulers. A steal-time-based governor targets virtual-machine scheduling. BPF programs get improved loop verification. TCP gains the ROCCET congestion-control algorithm. Anyone running VM fleets or tuning host schedulers should check the details before upgrading.

One caveat for planning sits in the comments. A subscriber cites Greg K-H naming 7.3, not 7.4, as the next LTS kernel. The question matters because Debian expects to release Debian 14, code-named Forky, in mid-2027. If you were holding out for 7.4 as the long-term kernel, it will not be.
