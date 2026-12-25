---
id: ef08b69e83
title: Lazarus deploys rewritten BLINDINGCAN backdoor with Chrome and Edge password decryption
original_title: Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords
url: https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-25"
published_at: "2026-12-25T10:01:01.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - lazarus
  - blindingcan
  - backdoor
  - north-korea
  - password-theft
  - news
why_read: >-
  The original report details the rewritten backdoor's command set, crypto design, and Chrome and
  Edge password decryption tooling.
rank: 3
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Researchers have identified a new generation of the BLINDINGCAN backdoor in use by the North Korea-linked Lazarus Group, also known as Hidden Cobra. It was used against a machine in Japan in November 2026. The code is rewritten from scratch, but it keeps the command set and response formats of earlier builds. It now uses X25519 key agreement, ChaCha20 encryption, and LZMA compression, and carries tools to decrypt passwords stored in Chrome and Edge.

The rewrite has direct detection consequences. Signatures built on earlier BLINDINGCAN binaries will not match this build, so file-based detection rules need review. The unchanged command set and response formats mean network detection logic written against older samples may still apply. The bundled password decryption tools put credentials saved in Chrome and Edge at risk on any host where the backdoor runs.

The source text is truncated mid-sentence, so the delivery method, infection chain, and full command set are not covered here. The confirmed details are the rewrite, the cryptographic changes, the Japan target, and the browser password decryption tools. Anything beyond that should be checked against the full report.
