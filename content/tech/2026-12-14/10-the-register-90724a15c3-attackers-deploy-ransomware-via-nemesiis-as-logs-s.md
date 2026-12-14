---
id: 90724a15c3
title: Attackers deploy ransomware via NemesIIS as logs suggest 96 compromised organizations
original_title: Microsoft's NemesIIS nightmare deepens as ransomware crews pile in
url: >-
  https://www.theregister.com/cyber-crime/2026/12/14/microsofts-nemesiis-nightmare-deepens-as-ransomware-crews-pile-in/5316408
source: The Register
kind: news
section: security
date: "2026-12-14"
published_at: "2026-12-14T14:31:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - nemesiis
  - ransomware
  - dotnet
  - exchange
  - machine-keys
  - patching
  - news
why_read: >-
  The original details the in-memory ransomware mechanism, the attacker's own logs, and why patching
  alone may not be enough.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Unit 42 reported that an attacker exploited NemesIIS, tracked as CVE-2026-142748, to deploy Sorry ransomware on an unpatched Exchange server the firm ran as a honeypot. The critical flaw allows unauthenticated remote code execution on servers running classic ASP.NET. File encryption can begin within seconds of successful exploitation. The ransomware runs in memory using legitimate Microsoft processes, which helps it evade tools that rely on file-based detection.

Unit 42 also saw the flaw used to install cryptocurrency miners and gain a more permanent foothold on vulnerable servers. A second Sorry deployment was sighted over the weekend. The researchers warned the attack could disrupt Exchange services including Outlook on the web.

Separately, SOCRadar gained access to an attacker's own exposed server and its logs. These suggest US government systems were compromised within hours of public proof-of-concept code appearing last Wednesday. The updated count is 92 hosts with webshells across 78 organizations, with SYSTEM-level execution on 38 hosts, and compromises across 96 organizations in total. Apparent victims include 44 US local government bodies, 10 state bodies and 10 federal entities, among them the departments of Energy and the Interior.

Those figures come from the attacker's records and have not been independently verified. Huntress, by contrast, counted 1,579 compromised IIS servers across 1,437 organizations by Wednesday evening. Patching alone may not be enough. Unit 42 and SOCRadar both observed attackers targeting ASP.NET machine keys, which if stolen could allow access to a server even after the flaw is patched. Unit 42 recommends rotating machine keys and investigating affected systems for signs of compromise.
