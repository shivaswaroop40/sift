---
id: ea50a8b83c
title: Deutz update server compromised to push credential-stealing malware to 1,000 devices
original_title: Supply Chain Attack on Engine Manufacturer Impacts Hundreds of Organizations
url: >-
  https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/
source: SecurityWeek
kind: news
section: cloud-and-supply-chain
date: "2026-12-16"
published_at: "2026-12-15T12:54:33.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - supply-chain
  - credential-theft
  - deutz
  - agentic-tooling
  - malware
  - news
why_read: >-
  Microsoft's report details the compromised update path, the credential targets, and the
  containment steps to take if your estate runs SerDia.
rank: 10
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Attackers compromised deutz-diagnose[.]de, the domain serving updates for Deutz AG's SerDia engine-diagnostic software, and used it to push credential-stealing malware to the German engine maker's customers. Microsoft saw the first infections on 2 December, with widespread distribution the next day, and estimates more than 1,000 devices across hundreds of enterprises were affected. The official deutz.com domain was not impacted.

The updater wrote malicious scripts, a launcher, a shortcut, a PowerShell helper and DLLs to customer devices, persisting through the all-users Startup folder. VBScript files harvested browser sessions, the Windows credential manager, DPAPI files, SSH keys, AWS and git credentials, Kubernetes, Docker and NPM configuration, vault tokens and remote access tool data. Any shop running SerDia should treat connected endpoints and their stored secrets as exposed.

Microsoft could not confirm the specific SerDia update script was compromised but calls it the likely update path. The collection script was revised and re-delivered seven times in under two hours, a pace Microsoft says is consistent with agentic tooling. It believes the attack was likely automated with AOF, an agentic offensive framework possibly derived from Artex, which was removed from GitHub in October 2026 but lives on in forks and archived copies.

Microsoft advises isolating affected devices, removing the persistence, rotating credentials, keys, sessions and tokens, and rebuilding endpoints. It also says to block or disable the updater until Deutz publishes verified recovery guidance, and to suspend it in deployment shares, internal mirrors and software-distribution workflows. Devices that received payloads should be reviewed even without recorded execution, because the scripts run at a later sign-in.
