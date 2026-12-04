---
id: d46e1927d2
title: Device-code phishing registers rogue Windows devices in 305 Entra ID tenants
original_title: Device-code phishing campaign plants rogue devices in 305 Entra tenants
url: >-
  https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-04"
published_at: "2026-12-03T14:14:17.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - device-code-phishing
  - entra-id
  - microsoft-365
  - primary-refresh-token
  - huntress
  - conditional-access
  - news
why_read: >-
  The original has Huntress's indicators, including the device naming pattern and default Windows
  build, plus the remediation order for rogue Entra devices.
rank: 5
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Huntress reports a device-code phishing campaign that registered 468 rogue Windows devices across 326 identities in 305 organisations during November. Victims were tricked into entering an attacker-generated code on Microsoft's real sign-in page. The attacker then used the resulting tokens to register a device and obtain a Primary Refresh Token (PRT).

The registered device gives persistent single sign-on access that survives a password reset. Huntress says the aim appears to be data theft from OneDrive, SharePoint and Exchange. If you only reset credentials, the attacker keeps access. Removing the rogue device must come first.

Huntress found all registrations reported the Windows build 10.0.19041.928, which is the default in the open-source ROADtools toolkit. It suspects the tool was abused. In the first two weeks, 276 devices were registered at 168 organisations, named "MH-" followed by 16 uppercase hex characters. Across the campaign, 46 device names appeared, some in up to 24 unrelated organisations.

Microsoft recommends blocking device-code authentication through Entra Conditional Access wherever it is not needed. Huntress also advises users to enter device codes only when they started the sign-in themselves or a trusted party did.
