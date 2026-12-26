---
id: 8fc8dce31a
title: Attacker used Indonesian university's OPNsense firewall to scan 351,000 WordPress sites
original_title: Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites
url: https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-26"
published_at: "2026-12-25T18:28:52.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - wordpress
  - opnsense
  - censys
  - scanning
  - attack-infrastructure
  - news
why_read: >-
  Read the original for the full Censys breakdown, including the two university IP addresses used as
  scanning infrastructure.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Censys researchers have disclosed a large-scale campaign in which a threat actor used an Indonesian university's firewall as attack infrastructure against WordPress sites. The traffic came from 103.69.197[.]43 and 103.69.197[.]44, addresses the researchers attribute to one university network and identify as a single FreeBSD-based OPNsense firewall. The campaign scanned over 351,000 sites.

Scanning from a legitimate university address range is harder to separate from benign academic traffic, so IP reputation alone is a weak signal here. The case also shows a perimeter security device repurposed as offensive infrastructure. Firewall appliances deserve monitoring for unexplained outbound traffic, not just configuration as a control point.

The public excerpt is short. It does not cover what the actor did after scanning, which WordPress components were probed, or how the firewall came to be used. Those details sit in the full report, credited to Censys researchers including Andrew Northern.
