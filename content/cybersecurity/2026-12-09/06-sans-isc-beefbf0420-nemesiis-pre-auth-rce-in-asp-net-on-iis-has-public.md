---
id: beefbf0420
title: NemesIIS pre-auth RCE in ASP.NET on IIS has public exploits and SANS raises Infocon to yellow
original_title: NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
url: https://isc.sans.edu/diary/rss/33592
source: SANS ISC
kind: blog
section: vulnerabilities
date: "2026-12-09"
published_at: "2026-12-09T15:34:03.000Z"
authors: []
comments: null
tags:
  - iis
  - asp-net
  - rce
  - cve-2026-142748
  - patch-now
  - machinekey
  - blog
why_read: >-
  A short, urgent note from SANS on who is affected, why SYSTEM access is easy, and the MachineKey
  rotation step that patching alone does not cover.
rank: 6
interest_score: 7.3
depth_score: 6
novelty_score: 7
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

NemesIIS (CVE-2026-142748) is a pre-authentication remote code execution flaw in the ASP.NET runtime compilation pipeline on Microsoft IIS. Microsoft patched it in the December bundle on 8 December. A proof of concept is public, and SANS says working code execution exploits are already circulating. It raised Infocon to yellow because the flaw could easily be made wormable.

Every IIS server running ASP.NET on the .NET Framework is vulnerable unless patched. Servers running ASP.NET Core or .NET 5 and later are not affected. The author says exploitation takes a single request. A screenshot from a real-world setup shows code running as the default app pool account.

Escalation to SYSTEM is described as trivial. The app pool account holds SeImpersonatePrivilege by default. An exposed, unpatched IIS server should be treated as one request away from full compromise.

Patching may not be enough for exposed servers. An attacker could have dumped the MachineKey before the patch and then use it for RCE through deserialisation, which the author says is there as a feature. SANS advises rotating the MachineKey on any public server that went unpatched.
