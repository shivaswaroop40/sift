---
id: 51e3b5afe9
title: Netfilter flaw lets crafted IPv6 packets bypass Linux stateful firewall rules
original_title: Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass Firewalls with Crafted IPv6 Packets
url: https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-04"
published_at: "2026-12-03T18:23:43.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - linux-kernel
  - netfilter
  - ipv6
  - firewall
  - cve-2026-139281
  - news
why_read: >-
  Read the original for the full advisory detail, as the source text here is short and does not list
  affected versions or fixes.
rank: 4
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

A flaw in the Linux kernel's Netfilter connection tracking lets a remote attacker send crafted IPv6 traffic past stateful firewall rules. The traffic can reach services those rules are meant to block. The bug is tracked as CVE-2026-139281 and Red Hat rates it 9.1 out of 10.

The attack needs no credentials and no user interaction. It applies only where fragmented IPv6 traffic reaches a vulnerable kernel. The headline describes the bug as 21 years old.
