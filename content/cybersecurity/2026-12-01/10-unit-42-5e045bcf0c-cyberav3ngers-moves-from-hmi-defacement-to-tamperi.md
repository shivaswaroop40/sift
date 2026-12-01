---
id: 5e045bcf0c
title: CyberAv3ngers moves from HMI defacement to tampering with safety logic on exposed PLCs
original_title: The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting
url: https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-01"
published_at: "2026-11-30T22:00:04.000Z"
authors:
  - Unit 42
comments: null
tags:
  - cyberav3ngers
  - ics
  - plc
  - water-sector
  - nation-state
  - operational-technology
  - research
why_read: >-
  The original lists the hosting providers, ports and indicators you can monitor, and sets out how
  the actor's tooling grew across vendors over 18 months.
rank: 10
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Unit 42 tracks a campaign by TGR-STA-1128 (CyberAv3ngers, Storm-0784) against internet-exposed industrial control systems in US water and wastewater and UK energy organisations. The group has moved from late-2023 splash-screen defacements to hands-on-keyboard changes to control and safety logic. Unit 42 cites CISA advisory AA26-097A for the operational impact, including degraded alarms and loss of view and control.

The actors reach PLCs that are directly exposed to the internet, likely using standard engineering workstation software rather than custom malware. Once connected, they can extract project files, modify or delete logic including add-on instructions, and alter values shown on HMI and SCADA displays. Unit 42 says this does not imply a flaw in the vendors' products. The cause is network exposure.

The infrastructure is long-lived. Unit 42 found over 65 hosts across 11 ports tied to engineering software, licensing and industrial protocols, mostly on European VPS providers such as BelCloud, Ultahost, MivoCloud, CDNEXT/Datacamp, WorldStream and M247. One BelCloud host was under actor control from January 2024. Tooling spread from one vendor to several between February 2025 and August 2026.

The mitigation advice is largely standard: remove direct internet exposure of OT assets, use MFA on remote access, apply vendor controls such as CIP security, and use microsegmentation. The report also suggests network-layer virtual patching for legacy PLCs and HMIs. The source text is truncated, so some indicators and capability detail are not covered here.
