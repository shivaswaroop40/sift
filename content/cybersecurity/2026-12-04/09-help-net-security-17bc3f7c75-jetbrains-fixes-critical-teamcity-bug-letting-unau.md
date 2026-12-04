---
id: 17bc3f7c75
title: JetBrains fixes critical TeamCity bug letting unauthenticated attackers impersonate build agents
original_title: >-
  Critical TeamCity flaw lets unauthenticated attackers pose as build agents, grab secrets
  (CVE-2026-136858)
url: https://www.helpnetsecurity.com/2026/12/03/teamcity-vulnerability-cve-2026-136858-fixed/
source: Help Net Security
kind: news
section: cloud-and-supply-chain
date: "2026-12-04"
published_at: "2026-12-03T14:44:24.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - teamcity
  - jetbrains
  - ci-cd
  - authentication-bypass
  - supply-chain
  - cve-2026-136858
  - news
why_read: >-
  The original gives JetBrains' patched versions, the reverse proxy restriction and the log entry
  that may reveal a takeover attempt, plus context on earlier TeamCity exploitation.
rank: 9
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

JetBrains has patched CVE-2026-136858, a critical authentication bypass in TeamCity On-Premises. An attacker who can reach the server over HTTP(S) needs no account to impersonate a legitimate build agent. They could intercept builds assigned to that agent, read the secrets passed to it, and tamper with build results and artifacts. JetBrains has not described the root cause.

Build agents often receive deployment keys, cloud tokens and package registry passwords. Tampered artifacts could also run attacker code in downstream builds, so this is a supply chain risk. JetBrains says it knows of no exploitation, and found no sign of abuse in TeamCity Cloud. Researcher Jiawei Guo reported the flaw on 24 November 2026.

The history is poor. This is the second critical unauthenticated TeamCity flaw in about four months. CVE-2026-63077 was added to CISA's Known Exploited Vulnerabilities catalogue roughly a week after disclosure. Earlier authentication bypasses, CVE-2023-42793 and CVE-2024-27198, were used by state-sponsored and financially motivated actors.

Fixed versions are 2026.1.7, 2026.2.3 and 2026.3. A security patch plugin covers only this flaw and supports TeamCity 2021.2 and later. JetBrains also advises limiting /app/agents and its subpaths at a reverse proxy to expected agent IPs. In teamcity-server.log, a message about an existing agent with a different authorization token, where the token is non-empty, may indicate a takeover attempt.
