---
id: 4afcd09022
title: Compromised DEUTZ SerDia updates delivered infostealer to over 1,000 devices
original_title: AI-powered attack hijacked DEUTZ SerDia updates to push infostealer
url: >-
  https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-16"
published_at: "2026-12-15T20:00:03.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - supply-chain
  - infostealer
  - agentic-ai
  - credential-theft
  - windows
  - update-hijacking
  - news
why_read: >-
  You will get Microsoft's breakdown of the attack chain, the agentic indicators, and the full
  remediation checklist from the original report.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Attackers breached the hosting service for DEUTZ's SerDia diagnostic software update channel and pushed malicious updates that harvested credentials from client devices. Microsoft Threat Intelligence found the infostealer reached more than 1,000 devices across hundreds of organisations. Microsoft attributes the operation to an agentic offensive framework likely derived from the ARTEX tool, which has featured in a run of recent attacks. Field Effect documented the same campaign on 4 December.

The speed of iteration is the notable signal. Microsoft observed seven distinct versions of the credential collection script delivered within one hour and 43 minutes, alongside numerical task identifiers and rapid modifications to collection logic. The malware persists through a Windows Startup entry, runs VBScript, PowerShell and DLL components, and steals browser passwords, cookies, SSH keys, cloud and npm credentials, VPN configurations, email data, and SerDia and Sontheim license files. Exfiltration runs over HTTPS to a PHP endpoint on the compromised infrastructure.

Microsoft advises isolating affected devices and disabling the compromised DEUTZ updater until a verified release is available. Defenders should check Windows Startup and Group Policy locations for persistence, review network logs for signs of exfiltration, rotate exposed passwords, SSH keys, cloud and remote-access secrets, revoke sessions and refresh tokens, and rebuild confirmed compromised machines.
