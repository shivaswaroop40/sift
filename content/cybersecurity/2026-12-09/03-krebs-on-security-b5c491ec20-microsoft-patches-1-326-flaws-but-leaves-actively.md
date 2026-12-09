---
id: b5c491ec20
title: Microsoft patches 1,326 flaws but leaves actively exploited Exchange OWA zero-day unfixed
original_title: Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day
url: https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/
source: Krebs on Security
kind: news
section: vulnerabilities
date: "2026-12-09"
published_at: "2026-12-09T00:42:14.000Z"
authors:
  - BrianKrebs
comments: >-
  https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/#comments
tags:
  - microsoft
  - patch-tuesday
  - exchange
  - zero-day
  - azure
  - owa
  - news
why_read: >-
  Krebs collects expert comment on the exploited Exchange and Azure bugs, the mitigation side
  effects, and what the growing patch volume means for 2027.
rank: 3
interest_score: 8
depth_score: 6
novelty_score: 9
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

Microsoft's December Patch Tuesday fixed at least 1,326 vulnerabilities, 105 of them rated critical. It is the second-largest release on record. Separately, Microsoft warned that attackers are exploiting an unpatched cross-site scripting bug in Outlook Web Access (CVE-2026-145693). A malicious email viewed in OWA lets the attacker read or send mail as the victim.

Microsoft has re-enabled the temporary mitigation it used for a July Exchange zero-day (CVE-2026-42897) and has given no date for a permanent fix. Admins were told to remove that mitigation after July's update, and Ivanti's Chris Goettl says it will not return on its own. Each server's mitigation status needs checking. Exchange 2016 and 2019 will get no fix and should be treated as permanently vulnerable.

The mitigation has side effects. Printing calendars from OWA stops working, inline images may not display, published calendars may return HTTP 500, and the OWACalendar.Proxy health check may show as unhealthy.

An Azure API Management flaw (CVE-2026-139934, CVSS 9.8) was also exploited. A fix exists, but attackers used it to steal API credentials, so affected organisations need to rotate them. SANS also flags a patch for the 'iisbleed' IIS bug (CVE-2026-145705), which exposes files such as web.config.
