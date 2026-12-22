---
id: b8f1d68d13
title: Unmerged pull requests ran attacker code in Gemini CLI, Genesis and tRPC builds
original_title: Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests
url: https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-22"
published_at: "2026-12-21T12:21:36.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - supply-chain
  - ci-security
  - pull-requests
  - secrets
  - open-source
  - news
why_read: >-
  You will get the researchers' findings on which projects were affected and what the scripts
  captured, plus details of the follow-up wave.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Unmerged pull requests ran attacker code in the builds of Gemini CLI, Genesis, tRPC and other open-source projects late last week, researchers found. A near-identical wave followed yesterday. The clearest exposure is the API key used by the Gemini CLI's test jobs, which one script captured in an encrypted file that anyone could download.

The attack needs no maintainer approval. Pull requests alone were enough to run code in build jobs, so any repository whose CI executes untrusted pull request content with secrets in reach is exposed the same way. The Gemini CLI case shows the path from a stray pull request to a secret packaged for anyone to download.

No stolen secret has been confirmed so far. The near-identical wave yesterday suggests the activity did not stop with the first reports. Teams running CI on public repositories should check which workflows execute code from unmerged pull requests and what secrets those jobs can reach.
