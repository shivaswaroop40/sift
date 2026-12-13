---
id: 4835b21582
title: Attackers use ARTEX AI to hunt ASP.NET machine keys on NemesIIS-breached servers
original_title: NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access
url: https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-13"
published_at: "2026-12-12T10:10:06.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - nemesiis
  - artex-ai
  - asp-net
  - machine-keys
  - post-exploitation
  - news
why_read: >-
  Microsoft's report on how attackers used ARTEX AI to sweep breached ASP.NET servers for machine
  keys and credentials.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Microsoft said on Friday that attackers using the ARTEX AI framework searched compromised servers for machine keys, database credentials, and other secrets. The servers had been broken into through the NemesIIS flaw in classic ASP.NET. On one server, the first command ran about a second after the server compiled the attackers' code, and the search continued for the next 21 minutes.

The focus on machine keys matters because they can preserve access after the flaw is patched. For teams that have patched NemesIIS, that means a patched server is not necessarily a clean server. Any host compromised before the fix should be checked for stolen keys and credentials.

The one-second gap between the server compiling the attackers' code and the first command suggests the search was automated rather than manual. Microsoft does not say whether the searches turned up usable secrets, so the extent of any theft is unclear.
