---
id: 234f8667e7
title: Four gVisor flaws chained to escape the sandbox and gain root on the host
original_title: Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root
url: https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-09"
published_at: "2026-12-09T12:40:00.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - gvisor
  - container-escape
  - sandbox
  - google
  - privilege-escalation
  - vulnerability-research
  - news
why_read: >-
  The original should carry the full chain, the fixed versions and any guidance for operators
  running untrusted containers on gVisor, none of which the available text includes.
rank: 4
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Researchers at the vulnerability discovery platform Xint say they chained four vulnerabilities in gVisor, Google's open-source sandbox for untrusted code. A malicious container image could break out and run code as root on the host machine.

The escape worked in gVisor's default configuration. The source says the last fix shipped last week. The text is truncated, so it does not give CVE identifiers, affected versions or the technical detail of each flaw.
