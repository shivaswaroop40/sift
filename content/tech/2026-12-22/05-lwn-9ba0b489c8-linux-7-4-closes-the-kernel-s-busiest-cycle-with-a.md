---
id: 9ba0b489c8
title: Linux 7.4 closes the kernel's busiest cycle with a record 23,816 changesets
original_title: "[$] Some 7.4 kernel development statistics"
url: https://lwn.net/Articles/1114209/
source: LWN
kind: news
section: systems
date: "2026-12-22"
published_at: "2026-12-21T15:19:30.000Z"
authors:
  - corbet
comments: null
tags:
  - linux-kernel
  - kernel-development
  - stable-kernels
  - statistics
  - news
why_read: >-
  The full article breaks down where 7.4's record 23,816 changesets came from and examines the
  recently concluded 5.15 and 5.10 stable kernels.
rank: 5
interest_score: 6.7
depth_score: 8
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

The 7.4 kernel was released on December 20, closing the busiest development cycle in the project's history. A total of 23,816 non-merge changesets were pulled into the mainline, adding a net 755,000 lines of code. That works out to nearly 16 patches per hour across the 63-day cycle.

That pace matters to anyone who ships or tracks the kernel. Faster mainline churn means larger diffs for reviewers and more backports into the stable trees. Anyone carrying out-of-tree patches faces more rebase work at this rate. The article goes on to examine where the changesets came from, with a side trip into the recently concluded 5.15 and 5.10 stable kernels.
