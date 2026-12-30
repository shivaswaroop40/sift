---
id: b1ba506852
title: PaperCut patches seven flaws chained for remote code execution in zero-day attacks
original_title: PaperCut patches seven flaws exploited in zero-day attacks
url: >-
  https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-30"
published_at: "2026-12-29T20:36:45.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - papercut
  - zero-day
  - remote-code-execution
  - patching
  - print-management
  - news
why_read: >-
  The original lists all seven CVEs with severity scores, PaperCut's indicators of compromise, and
  the vendor's patching and rebuild guidance for affected servers.
rank: 8
interest_score: 6.7
depth_score: 5
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

PaperCut has shipped emergency updates for its NG and MF print management software, fixing seven vulnerabilities in versions 26.0.8 and 25.0.15. Some were exploited in zero-day, AI-assisted attacks against internet-exposed servers, with attackers chaining up to four flaws across multiple steps to gain remote code execution. The most severe are CVE-2026-160619, remote code execution via Java deserialization of untrusted data, and CVE-2026-160620, privilege escalation through improper Unicode handling, both rated 9.2 critical.

Every previously released version of PaperCut NG and MF on Windows, Linux and macOS is affected. Versions 24.x and earlier receive no fixes, so deployments on those branches must move to 25.x or 26.x. PaperCut advises administrators to block inbound internet access until updates are installed and verified, and to patch internet-facing installations first. The company acknowledged the timing is disruptive but said it could not wait until the new year.

PaperCut did not say which four of the seven flaws were used in the observed attacks, and has not disclosed details about the attackers or the number of organisations targeted. The flaws were identified through analysis of a small number of attacks on public-facing servers, with assistance from the Anthropic Threats team and Attack Delta.

PaperCut published indicators of compromise covering rogue account names, unauthorised scan actions, configuration changes, unexpected JAR files, outbound connections to specific IP addresses and server log modifications. Where compromise is suspected, administrators should wipe and rebuild the Application Server and restore a clean backup. PaperCut Hive, Pocket, Mobility Print and Print Deploy are unaffected.
