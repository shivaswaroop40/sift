---
id: dcf0481bd4
title: CISA warns threat actors are using agentic offensive frameworks to speed up intrusions
original_title: Defending Against Malicious Use of Agentic Offensive Frameworks
url: >-
  https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
source: CISA Advisories
kind: advisory
section: defence
date: "2026-12-01"
published_at: "2026-11-30T12:00:00.000Z"
authors:
  - CISA
comments: null
tags:
  - cisa
  - agentic-ai
  - offensive-frameworks
  - artex
  - incident-response
  - detection
  - advisory
why_read: >-
  It gives a short, prioritised checklist from CISA for AOF-enabled intrusions, plus links to FBI,
  NCSC-UK, Cyber Centre, Google and Microsoft reporting on ARTEX and similar tools.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CISA says threat actors are using agentic offensive frameworks (AOFs), including ARTEX, Cairn, PentAGI, HexStrike and Cyber Strike AI, to intrude faster and at greater scale. The alert describes AOFs as LLM-driven frameworks that use agents to automate stages of offensive activity. As of November 2026, CISA has responded to numerous incidents across federal civilian agencies, SLTT governments and critical infrastructure.

CISA states that AOFs do not change the TTPs attackers use or the vulnerabilities they target. They widen the number of organisations hit and the variety of attack paths tried. For defenders, the exposure that matters is the same as before, but it will be probed sooner and more often, so slow patching and exposed assets carry more risk.

The recommended actions are mostly standard. Reduce internet-facing assets, patch promptly using BOD 26-04 for prioritisation, adopt phishing-resistant MFA, apply least privilege, and segment networks. Public-facing appliances and service principals should reach only the internal resources they need.

On detection, CISA advises offloading logs to a protected SIEM and watching for high-volume bursts of activity and disabled security tools. It also suggests checking outbound traffic for deviations, since AOFs may contact external services during exploitation or exfiltration. Teams should rehearse playbooks and forensic collection. The alert gives no incident counts or technical indicators.
