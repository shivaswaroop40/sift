---
id: d2a1aaccb6
title: Django releases patches for seven flaws, including critical CVE-2026-124827 RCE bug
original_title: New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation
url: https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-03"
published_at: "2026-12-02T13:30:23.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - django
  - rce
  - cve-2026-124827
  - patching
  - python
  - geodjango
  - news
why_read: >-
  The original may explain how the incomplete fix leads to code execution, which the excerpt here
  does not cover, and may detail the other six flaws.
rank: 3
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Django maintainers have released versions 6.1.4, 6.0.11 and 5.2.20 to fix seven security vulnerabilities. One of them, CVE-2026-124827, has a CVSS score of 9.0 and could potentially allow remote code execution.

The critical flaw has been codenamed Django4shell by Mohamed K. Fathy, head of cybersecurity at Robusta Technology Group. The source text describes it as an incomplete fix, but it cuts off before giving further detail.
