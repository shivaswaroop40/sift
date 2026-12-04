---
id: f8c048d576
title: Public GitHub commit history reveals two years of Chinese-speaking espionage commands
original_title: GitHub History Exposes Two Years of Chinese Espionage Orders
url: https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/
source: SecurityWeek
kind: news
section: threat-research
date: "2026-12-04"
published_at: "2026-12-03T16:04:12.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - espionage
  - github
  - gitdoor
  - operation-shadowcloud
  - bronze-sandcastle
  - c2
  - news
why_read: >-
  Read the original for the victim list, the regional team structure and Apiiro's caveats on what
  the command log does and does not prove.
rank: 10
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Apiiro decoded more than 80,000 commands from the public commit histories of GitHub repositories used by the GitDoor backdoor. Kaspersky exposed the campaign in November as Operation ShadowCloud. Sophos tracks the actor as Bronze Sandcastle. The operators deleted commands within hours, but the commits stayed visible. Apiiro found 104 repositories, 92 of them tied to victim machines.

The log suggests victims in 23 countries, including the US, Taiwan and the Philippines. Targets named include Taiwan's three main parties, military and infrastructure suppliers, the Philippine Coast Guard, and ministries in Argentina, Peru, Mexico and elsewhere. Apiiro says the work was split into regional teams, each with its own accounts, relay servers and implant builds.

For defenders, this shows that abusing GitHub, SharePoint and Ably for command and control can leave a durable record, and that deleting commands does not remove them from history. The actor kept working after Kaspersky's report, including against the KMT via Group Policy tasks. Apiiro also found 494 Windows programs, 170 side-loading DLLs and at least 87 GitDoor versions.

Apiiro cautions that a command is not proof of compromise. Deletions came in bulk sweeps, and implant output went to private repositories it did not open. Timing patterns, such as Beijing office hours and mainland holidays, led Apiiro to place the operators in mainland China.
