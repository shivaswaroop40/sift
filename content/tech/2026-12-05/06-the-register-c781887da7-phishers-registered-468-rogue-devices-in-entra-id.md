---
id: c781887da7
title: Phishers registered 468 rogue devices in Entra ID tenants across 305 organisations in November
original_title: Microsoft 365 phishers make themselves at home in hundreds of corporate networks
url: >-
  https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595
source: The Register
kind: news
section: security
date: "2026-12-05"
published_at: "2026-12-04T14:01:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - entra-id
  - microsoft-365
  - phishing
  - device-code
  - incident-response
  - huntress
  - news
why_read: >-
  The original has the detection indicators and the mitigation list for rogue Entra ID device
  registrations, which are worth checking against your own audit logs.
rank: 6
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Huntress reports 468 instances of attackers registering their own devices in Microsoft Entra ID environments during November. The activity traced to 326 compromised accounts across 305 organisations, and the campaign is ongoing. Victims are tricked into approving a device code login on Microsoft's real authentication page, so the attackers get session tokens without stealing passwords. One lure was a fake Adobe-protected NDA.

The attackers appear to use the public ROADtools toolkit to register Windows devices in the victim's tenant. This yields a Primary Refresh Token. Huntress says Microsoft invalidates a PRT on password change only when it was obtained with the password. Here it came from a phished token, so a reset does not evict the attacker.

This changes the incident response checklist. Revoking sessions and resetting credentials is not enough, and admins must also delete the rogue device from Entra ID. Huntress says the attackers reached Office and in some cases OneDrive, SharePoint and Exchange.

There are usable indicators. The fake devices report a Windows 10 build Microsoft stopped servicing in 2021, which is the ROADtools default. Most device names start with MH- followed by 16 uppercase hex characters. Residential proxy IPs were rarely reused, so IP blocklists help little. Conditional Access can block device code authentication, but only for those paying for it. Microsoft had not responded to The Register.
