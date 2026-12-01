---
id: 92accc88b2
title: Google and Anthropic AI models independently found an 18-year-old EDK II network-boot flaw
original_title: Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot
url: https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-01"
published_at: "2026-12-01T16:31:45.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - uefi
  - edk2
  - secure-boot
  - cve-2026-97631
  - ai-vulnerability-research
  - network-boot
  - news
why_read: >-
  Read the original for the full account of how the flaw works, though the supplied text is cut off,
  so check it for affected versions and fixes.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

AI models at Google and Anthropic independently found a critical flaw in the network-boot code of EDK II, the open-source UEFI reference implementation. The companies said so in accounts published last week and on Monday. Both finds came months before the October disclosure.

The bug is tracked as CVE-2026-97631 and is 18 years old. It lets an attacker who can reach a machine over the network while it boots run code before the operating system loads. The headline also says it can bypass Secure Boot.
