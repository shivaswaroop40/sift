---
id: d05fd7cbac
title: Microsoft's December Patch Tuesday fixes 1,329 CVEs but leaves Exchange zero-day unpatched
original_title: Microsoft’s December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day
url: >-
  https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-09"
published_at: "2026-12-08T18:58:50.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - patch-tuesday
  - microsoft
  - exchange
  - zero-day
  - azure
  - entra-connect
  - news
why_read: >-
  The article gives the CVE breakdown by product, the two publicly disclosed flaws, and a clear
  reminder that the Exchange mitigation must stay in place.
rank: 12
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Microsoft's December 2026 Patch Tuesday addresses 1,329 CVEs in its own products. Windows accounts for 811 and Office for 220. SQL Server received more than 100 fixes and developer tools 78. None of the newly fixed flaws appears to have been exploited in the wild.

Two flaws were publicly disclosed before patching. CVE-2026-135312 lets an unauthenticated attacker with physical access use Windows Narrator from the lock screen to bypass sign-in restrictions and run code. The device must offer a Microsoft-account sign-in option. CVE-2026-20961 is an Entra Connect privilege escalation for authenticated attackers. Microsoft rates both 'exploitation less likely'.

The Exchange zero-day, CVE-2026-145693, remains unpatched. Organisations should keep Microsoft's mitigation in place until a fix ships. Microsoft also flagged exploitation of an Azure API Management flaw, CVE-2026-139934, which was patched in mid-November and used against targets including Norwegian energy firms.

Microsoft mentioned the exploitation of both issues in its December release notes. According to the report, it does not appear to have updated the original advisories with new information.
