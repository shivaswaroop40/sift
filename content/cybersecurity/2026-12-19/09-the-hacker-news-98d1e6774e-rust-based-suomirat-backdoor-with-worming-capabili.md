---
id: 98d1e6774e
title: Rust-based SUOMIRAT backdoor with worming capabilities delivered via ClickFix lures
original_title: New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks
url: https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-19"
published_at: "2026-12-18T17:45:31.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - suomirat
  - clickfix
  - backdoor
  - rust-malware
  - wordpress
  - kongtuke
  - news
why_read: >-
  Read the original for the full Elastic Security Labs analysis of SUOMIRAT's loader, its Rust
  agent, and the worming claims behind the headline.
rank: 9
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Elastic Security Labs researchers are reporting a new Rust-based backdoor called SUOMIRAT, deployed through ClickFix social engineering lures served on compromised WordPress sites and delivered via the KongTuke traffic distribution system. The implant arrives as a malicious loader DLL that decrypts, decompresses, and manually maps an embedded Rust agent into memory. The headline also attributes worming capabilities to the backdoor.

The delivery chain matters for detection. Because the lures are served from compromised WordPress sites, the infection vector is ordinary web browsing rather than an obviously malicious domain. Once the loader runs, it manually maps the Rust agent into memory, so disk-based scanning sees the DLL but not the payload it carries. Worming capability would also let one infected host spread without further user action.

The available text is short and cuts off mid-sentence. It does not describe how the worming works, what commands the Rust agent supports, or how the implant persists. The worming claim comes from the headline alone, so treat it as unconfirmed until the full Elastic write-up is read.
