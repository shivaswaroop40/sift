---
id: 380976745a
title: LWN article examines hardening of Linux kernel system-call dispatch against attack
original_title: "[$] Hardening system-call dispatch"
url: https://lwn.net/Articles/1110591/
source: LWN
kind: news
section: systems
date: "2026-12-03"
published_at: "2026-12-02T15:45:19.000Z"
authors:
  - corbet
comments: null
tags:
  - linux-kernel
  - system-calls
  - security
  - hardening
  - lwn
  - news
why_read: >-
  The full article is behind LWN's subscriber paywall and should cover the actual hardening work,
  which this excerpt does not describe.
rank: 11
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The source is the opening of an LWN article on hardening system-call dispatch in the Linux kernel. It explains that each system call has a unique number, and the kernel must map that number to a specific kernel function to call.

The text says this dispatch step has to be done carefully, because a failure would damage the integrity and security of the system. It adds that attackers often target dispatch for this reason. The excerpt cuts off mid-sentence.
