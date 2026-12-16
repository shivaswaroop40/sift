---
id: 600bfddac8
title: Supply chain attack on bex-co/bex leaks secrets through public GitHub Actions logs
original_title: Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs
url: https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-16"
published_at: "2026-12-15T16:22:43.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - supply-chain
  - github-actions
  - secrets
  - ci-security
  - log-redaction
  - news
why_read: >-
  The original spells out the malicious commits, the four compromised CI scripts, and how the log
  redactor was patched.
rank: 5
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Researchers have identified a software supply chain attack against the bex-co/bex repository. Malicious commits planted credential-harvesting hooks in four continuous integration scripts and patched the repository's own log redactor so the stolen data passed through. Production secrets then landed in the repository's public GitHub Actions build logs, turning a routine build artefact into an open exfiltration channel.

The attack turns a defence against itself. Log redaction exists to keep secrets out of public build logs, and the attacker patched it out before harvesting credentials. Teams that rely on CI secret masking should treat redaction code and CI scripts as high-value targets, and should alert on unexpected commits that touch either.

The report as available does not say how the malicious commits reached the repository, who is behind them, or how long the harvesting hooks ran before anyone noticed. Treat the mechanism as described, and treat both the attribution and the timeline as unknown.
