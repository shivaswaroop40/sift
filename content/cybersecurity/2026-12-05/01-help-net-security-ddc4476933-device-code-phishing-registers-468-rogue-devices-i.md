---
id: ddc4476933
title: Device code phishing registers 468 rogue devices in Entra ID tenants of 305 organizations
original_title: Hackers plant rogue devices in Microsoft Entra ID across 305 organizations
url: https://www.helpnetsecurity.com/2026/12/04/microsoft-entra-id-device-code-phishing/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-05"
published_at: "2026-12-04T12:41:06.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - entra-id
  - device-code-phishing
  - primary-refresh-token
  - huntress
  - roadtools
  - conditional-access
  - news
why_read: >-
  The report gives concrete audit-log indicators and the Entra ID controls Huntress recommends for
  finding and blocking rogue device registration.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 8
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

Huntress reports a device code phishing campaign in November that registered 468 attacker-controlled Windows devices in the Entra ID tenants of 305 organizations, tied to 326 user identities. A lure posing as an Adobe-protected NDA tricked victims into approving a code. A Python script then redeemed the tokens from another IP address and registered a device.

Device registration gives the attacker a Primary Refresh Token. Obtained this way, it keeps working after a password change and can satisfy Conditional Access policies that require registered devices. The attacker used it to reach Office, OneDrive, SharePoint and Exchange. Huntress says the device must be deleted, as a password reset alone does not remove access.

The devices share traits that can be hunted for. Each is named MH- followed by 16 uppercase hex characters, reports Windows build 10.0.19041.928 (the ROADtools default), and has no hardware identifiers. Sign-ins came through residential proxies, and no IP address hit more than two victims.

Detection coverage was thin. Only 36 organizations with an MH- device had Defender connected to Huntress, and Defender raised an incident for 25 of the 47 victims in those. Huntress has not tied the activity to a known actor and does not know how the device names are generated.
