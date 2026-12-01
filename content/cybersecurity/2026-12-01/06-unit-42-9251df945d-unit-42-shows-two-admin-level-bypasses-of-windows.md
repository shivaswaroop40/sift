---
id: 9251df945d
title: Unit 42 shows two admin-level bypasses of Windows Protected Process Light
original_title: "Pushing the Boundaries of PPL: EDR Tampering via PPLhost"
url: https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-01"
published_at: "2026-12-01T23:00:43.000Z"
authors:
  - Eli Birkan
  - Oriel Cochavi
comments: null
tags:
  - ppl
  - edr-tampering
  - lsass
  - windows
  - post-exploitation
  - credential-theft
  - research
why_read: >-
  The original should give the full mechanics of both techniques and the service-tampering behaviour
  that detection engineers can use to build hunts.
rank: 6
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Unit 42 researchers built a proof of concept called PPLhost that bypasses Protected Process Light (PPL) on Windows. It uses two techniques. Bring Your Own Vulnerable Service DLL downgrades a service to a vulnerable version, which allows tampering with EDR agents and code execution as PPL. Custom Service Routine uses a customised service entry point to dump LSASS memory.

Both techniques assume an attacker already holds a compromised administrative account. Microsoft was told and replied that because admin rights are required, the techniques do not cross a security servicing boundary. No patch is implied by that response.

PPL is meant to stop even administrators from reading LSASS secrets or terminating and injecting into EDR agents running at the Anti-Malware tier. These bypasses weaken both assumptions without needing a vulnerable kernel driver, which is the route the article describes as the usual alternative.

The source text is truncated before the technical detail of either technique, so the exact mechanics and any specific vulnerable DLLs are not covered here. Unit 42 frames the work as helping detection engineers spot subtle service tampering.
