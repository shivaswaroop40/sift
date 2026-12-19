---
id: 48f3d41ad1
title: Google Project Zero triggers critical Linux kernel TCP flaw without Multipath TCP
original_title: Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP
url: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-19"
published_at: "2026-12-19T07:23:54.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - linux-kernel
  - tcp
  - multipath-tcp
  - vulnerability
  - project-zero
  - news
why_read: >-
  You will get Jann Horn's lab method for triggering the kernel TCP flaw over one ordinary
  connection, and why disabling Multipath TCP is not a fix.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Google Project Zero researcher Jann Horn has published a lab test showing that a critical flaw in the Linux kernel's TCP code can be triggered over a single ordinary TCP connection. The result demonstrates that a server is not protected merely because Multipath TCP is switched off. A kernel fix has been available since October.

The finding matters for teams that treated disabling Multipath TCP as a mitigation. Ordinary TCP traffic reaches the vulnerable code path, so exposure is broader than the Multipath TCP setting suggests. The practical response is to apply the kernel fix rather than rely on configuration changes, since the patch has been available since October.

Horn ran the test on a modified kernel. The source text cuts off mid-sentence at that point, so what the modification widened is not stated, and neither are the exact conditions on unmodified kernels. Read the original write-up before assuming the trigger works against every stock kernel configuration.
