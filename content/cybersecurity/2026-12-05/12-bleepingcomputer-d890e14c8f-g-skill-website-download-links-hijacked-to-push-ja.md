---
id: d890e14c8f
title: G.SKILL website download links hijacked to push JavaScript backdoor
original_title: G.SKILL website hacked to distribute malware in software downloads
url: >-
  https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/
source: BleepingComputer
kind: news
section: incidents
date: "2026-12-05"
published_at: "2026-12-04T21:56:42.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - supply-chain
  - malware
  - backdoor
  - gskill
  - electron
  - windows
  - news
why_read: >-
  The original has the domains, file paths and the app.asar abuse technique, useful for building
  detections and deciding how to respond to affected machines.
rank: 12
interest_score: 6.7
depth_score: 5
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Attackers modified software download links on gskill.com to point to gskill[.]cfd, a domain registered on 1 December 2026 and hosted in Hungary. The links served ZIP archives holding an unsigned MSI installer. One sample posed as Trident Z Lighting Control. Users on Reddit reported unfamiliar startup entries after installing it, and at least one confirmed infection.

The installer drops a legitimately signed Twake Desktop executable. The executable itself is untouched. The attackers changed the app.asar archive so that a trojanized gui/main.js loads on launch. The malware therefore runs under a signed program. It sets itself to start at login and creates a unique victim ID.

It contacts a command-and-control server at privatel11ayer[.]com, sending the computer name, Windows username and campaign identifiers, including "gskill03". It polls about every three minutes. It can run JavaScript and download and launch further malware.

It is unclear when the site was compromised, how many people downloaded the files, or what follow-on payloads were deployed. G.SKILL had not responded to BleepingComputer. Affected users are advised to treat machines as compromised and ideally reinstall Windows.
