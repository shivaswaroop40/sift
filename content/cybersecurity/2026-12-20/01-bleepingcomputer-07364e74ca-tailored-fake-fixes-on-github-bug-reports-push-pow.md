---
id: 07364e74ca
title: Tailored fake fixes on GitHub bug reports push PowerShell malware
original_title: Fake fixes in OpenAI Codex, Claude Code GitHub Issues push malware
url: >-
  https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-20"
published_at: "2026-12-19T15:26:32.000Z"
authors:
  - Ax Sharma
comments: null
tags:
  - malware
  - github
  - social-engineering
  - powershell
  - open-source
  - news
why_read: >-
  You get the full command breakdown, ThreatFox indicators, screenshots of the malicious comments,
  and the researcher's counts across affected repositories.
rank: 1
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Attackers are posting tailored fake fixes as replies to GitHub bug reports, including in OpenAI's Codex and Anthropic's Claude Code repositories. A researcher counted 50 malicious comments from 36 accounts across 45 repositories. Each reply claims to have hit the same bug, invents a root cause that reuses error strings and version numbers from the original report, and tells the user to run a one-line PowerShell command. At least one bug reporter appears to have run it.

The campaign exploits the trust developers place in issue threads. Replies arrive within minutes of a report, and one on v2rayN correctly referenced details from a Chinese-language bug report, so the personalisation is convincing. Domain reputation offers little help. Seven vendors on VirusTotal flag the domain, while more than 50, including Google Safe Browsing, rate it clean. Moderation is inconsistent, and comments remain visible on Codex, v2rayN and Bambu Studio.

The command assembles the domain syslog[.]sbs from fragments so it never appears as plain text, then fetches and executes its contents in memory. Fragment splits vary between comments, likely to evade filters. According to ThreatFox, the domain only responds to requests with a PowerShell user agent and serves a base64 and XOR-encoded loader. That loader downloads a ZIP from 135.126.63[.]96 containing runtime.exe, an executable posing as Microsoft's Sysinternals WinObj utility. The final payload has not been determined.

The researcher says the personalisation suggests the comments may be AI-generated, though this is unconfirmed. The targets are not limited to AI coding tools. Bambu Studio is a 3D printing slicer and Audacity an audio editor. Anyone who ran one of these commands should treat the device as compromised and rotate credentials and tokens from a clean machine.
