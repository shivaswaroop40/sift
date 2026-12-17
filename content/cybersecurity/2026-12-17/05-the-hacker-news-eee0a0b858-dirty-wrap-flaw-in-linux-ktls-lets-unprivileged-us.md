---
id: eee0a0b858
title: Dirty Wrap flaw in Linux kTLS lets unprivileged users gain root
original_title: New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root Across Major Distributions
url: https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-17"
published_at: "2026-12-16T19:26:51.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - linux-kernel
  - privilege-escalation
  - ktls
  - container-escape
  - docker
  - news
why_read: >-
  You get the CVE number, the affected kernel subsystem, and the container-escape claim, though the
  truncated text omits versions and patch details.
rank: 5
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

A newly disclosed Linux kernel flaw, named Dirty Wrap and tracked as CVE-2026-145930, lets an unprivileged local user gain root on affected systems. The bug sits in kTLS, the kernel subsystem that handles TLS encryption for applications. A security researcher also reported using it to escape from Docker containers to the host, though only under certain conditions that the disclosure does not spell out.

The escalation path is what matters in practice. Any low-privilege foothold, such as a compromised service account or code execution as a normal user, becomes full root on the host. The reported Docker escape raises the stakes further, because a flaw that crosses the container boundary turns a compromised workload into a host-level compromise on shared container hosts.

The source text is truncated. It cuts off while stating how far back the vulnerable code dates, so affected kernel versions, patch availability, and the exact conditions for the container escape are not given. Treat distribution-specific impact as unconfirmed until vendor advisories land.
