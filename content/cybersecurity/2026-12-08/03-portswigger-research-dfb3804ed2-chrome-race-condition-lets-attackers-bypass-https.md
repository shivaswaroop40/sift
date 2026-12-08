---
id: dfb3804ed2
title: Chrome race condition lets attackers bypass HTTPS-First and force plain-HTTP navigation
original_title: Racing past HTTPS-First
url: https://portswigger.net/research/racing-past-https-first
source: PortSwigger Research
kind: research
section: vulnerabilities
date: "2026-12-08"
published_at: "2026-12-08T14:28:00.000Z"
authors: []
comments: null
tags:
  - chrome
  - https-first
  - race-condition
  - downgrade-attack
  - browser-security
  - portswigger
  - research
why_read: >-
  Read it for the exact Chrome source mismatch and working exploit code behind a practical
  HTTPS-First bypass.
rank: 3
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5
---

PortSwigger found a race condition in Chrome's HTTPS-Upgrades code that lets a page force a top-level navigation over plain HTTP on port 80, bypassing both the automatic upgrade and the 'ask before HTTP' warning. The bug stems from two mismatched checks: the interceptor looks at the tab's shared pending back/forward entry, while the throttle checks the navigation's own transition type, so a background iframe's history.back() can mask an unrelated main-frame navigation.

The exploit needs only one prior blocked navigation to a URL in the same tab, then a timed iframe back-navigation racing a main-frame navigation to that same URL. The race window is wide, around 70ms, and worked on the first attempt in testing. Any page that controls or opens a top-level context can exploit this, re-enabling downgrade attacks HTTPS-First was built to stop, including response tampering by network attackers.

This matters because HTTPS-First has been on by default since Chrome 154 and is widely relied on as a baseline protection against SSL-stripping style attacks. A mismatch like this quietly undermines that guarantee for any HTTP-only origin a site still touches, without any visible warning to the user.

PortSwigger used the bug to resurrect a 'CORS vulnerability with trusted insecure protocols' lab that had stopped working once HTTPS-First shipped, demonstrating credential-bearing data exfiltration via the downgraded HTTP page.
