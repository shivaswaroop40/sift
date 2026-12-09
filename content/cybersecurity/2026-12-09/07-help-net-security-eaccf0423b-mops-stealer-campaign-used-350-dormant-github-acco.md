---
id: eaccf0423b
title: Mops Stealer campaign used 350 dormant GitHub accounts to host 3,500 malicious repositories
original_title: Hackers stockpiled hundreds of GitHub accounts for months before flooding the site with malware
url: https://www.helpnetsecurity.com/2026/12/09/github-infostealer-campaign-mops-stealer/
source: Help Net Security
kind: news
section: cloud-and-supply-chain
date: "2026-12-09"
published_at: "2026-12-09T12:50:53.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - infostealer
  - github
  - mops-stealer
  - supply-chain
  - malware
  - ai-coding-tools
  - news
why_read: >-
  Read it for the campaign's mechanics, including the fake-popularity tactics and the targeting of
  AI coding tool folders, and for the indicators of compromise Socket published.
rank: 7
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Socket found more than 3,500 malicious repositories across over 350 GitHub accounts, grouped into 220 lure families, spreading the Mops Stealer infostealer. Most accounts were registered between June and September 2026 and sat idle for about two months. About 95% of the repositories appeared in a 22-hour window on 24 and 25 November. Socket says these figures are minimums.

A script forked repositories, once producing 162 forks in a minute. Accounts copied each other more than 3,400 times, some lures reached 206 stars within a day, and hourly automated commits faked activity. Each repository used the same template and a GitHub Pages site that hid the download link until a script decoded it in the browser.

The lure was a roughly 5 MB ZIP protected with the password "2026", which Socket believes keeps scanners out. Inside is a Rust-based Windows installer that disables some protections, escalates privileges and drops a loader. The loader fetches more components from a C2 server, checks for virtual machine drivers and uses obfuscated code.

The stealer targets browser data, crypto wallets, password managers, 2FA extensions, Discord, Telegram, VPN and remote access credentials. It also takes Steam and game launcher logins, and the full Claude, Codex and Gemini folders from user profiles. GitHub showed at least 2,446 downloads, which does not confirm infections. GitHub removed 112 repositories and over 150 accounts, but thousands of copies remained.
