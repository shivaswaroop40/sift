---
id: 6b26a72518
title: Unpatched SMB signing flaw lets attackers forge Windows file-sharing traffic
original_title: Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server
url: https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-24"
published_at: "2026-12-24T06:32:03.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - smb
  - windows
  - microsoft
  - aes-gmac
  - signing
  - vulnerability
  - news
why_read: You get Microsoft's full warning on the flaw, with more detail than this excerpt covers.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Microsoft has warned that Windows 11 and Windows Server carry an unpatched flaw in SMB signing, the protection meant to stop file-sharing traffic being tampered with in transit. An attacker who can intercept a session signed with the AES-GMAC algorithm can forge that session's traffic. They can then read, change, or delete any files the signed-in user can access, without needing an account on the server.

SMB signing exists to stop tampering with file-sharing traffic in transit. A flaw that defeats it removes that guarantee for AES-GMAC sessions, meaning traffic that checks out as signed can still be forged. The attack needs no account on the server, so the attacker's requirement is a position to intercept the session rather than credentials.

The flaw is unpatched, so there is no update to deploy at the time of the warning. Exposure depends on two conditions stated in the warning. The session must be signed with the AES-GMAC algorithm, and the attacker must be able to intercept the traffic in the first place. Both conditions narrow the exposure.
