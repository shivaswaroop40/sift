---
id: c02b6554c8
title: Microsoft details ShadowWraith backdoor that compiles operator-sent C# in memory
original_title: Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory
url: https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-13"
published_at: "2026-12-12T09:44:28.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - shadowwraith
  - turla
  - backdoor
  - windows
  - in-memory-compilation
  - dotnet
  - news
why_read: >-
  You get Microsoft's fuller technical description of ShadowWraith, including the detail this
  excerpt cuts off.
rank: 5
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Microsoft said yesterday that attackers suspected of belonging to Russia's Turla espionage group are using a Windows backdoor named ShadowWraith. The backdoor compiles and runs C# source code sent by its operators in memory on an infected machine. Because the code arrives from the operators, the backdoor's behavior is set after infection rather than being fixed in the file.

For defenders, this matters because the dropped file carries almost no fixed capability. Static analysis and signatures on the binary will not reveal what the implant does, since the malicious logic is supplied later and compiled in memory. Detection effort has to shift toward the compilation and loading activity on the host, rather than the file's contents alone.

Treat the Turla attribution as suspected rather than confirmed. Microsoft's wording says the attackers are suspected of belonging to the group. The available report text also cuts off early, so details such as initial delivery, persistence, or the campaigns where ShadowWraith appeared are not covered here.
