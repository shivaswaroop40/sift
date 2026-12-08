---
id: e19b8df04e
title: Microsoft's Hyenas AI agents find 225 new Windows vulnerabilities, all now patched
original_title: AI vulnerability discovery runs inside the Windows build pipeline
url: https://www.helpnetsecurity.com/2026/12/08/microsoft-ai-finds-windows-vulnerabilities/
source: Help Net Security
kind: news
section: vulnerabilities
date: "2026-12-08"
published_at: "2026-12-08T07:30:59.000Z"
authors:
  - Mirko Zorz
comments: null
tags:
  - ai-agents
  - windows
  - vulnerability-research
  - cve
  - linux-kernel
  - microsoft
  - news
why_read: >-
  The original details the agent architecture, the Linux and open-source evaluation numbers, and the
  limits the authors admit, including low report precision and model refusals to write
  proof-of-concept code.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Microsoft researchers, with Arizona State University and UC San Diego, built Hyenas, a team of AI agents wired into the Windows build and test pipeline. It found 225 previously unknown Windows vulnerabilities that now have CVEs, and 266 across Windows, the Linux kernel and some open-source projects. Of those, 196 (73.7%) are rated critical or high. All have been patched.

Examples include CVE-2026-33827, a use-after-free in tcpip.sys handling IPv4 source routes, and CVE-2026-33824, a double-free in IKEv2 fragment reassembly in ikeext.dll. Both could allow unauthenticated remote code execution, the second as LocalSystem. Exposure now sits with machines that have not installed the fixes.

Hyenas splits the work across agents. Some build a threat model, auditors and up to five specialists from a library of 151 examine each function, a validator drops unreachable candidates, and a prover writes and replays a proof of concept on a fresh machine. On Linux, one kernel commit covering about 5% of the code gave 33 CVEs, 24 critical or high.

Precision is weak. Against 294 vulnerabilities disclosed after GPT-5.4 finished training, Hyenas caught 60.7%, but only 22.9% of its reports matched a known bug. Real but undisclosed finds counted as misses, so the true rate is unclear. Runs cost an average of $4,718 in LLM fees on a narrowed scan of 193,000 lines.
