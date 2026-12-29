---
id: 6c9bf39c7e
title: Attackers abuse legitimate RMM clients for RAT-like control, Unit 42 finds
original_title: "Abuse With RMMs: The Needle in a Haystack"
url: https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-29"
published_at: "2026-12-28T15:00:14.000Z"
authors:
  - Rem Dudas
  - Sun Obziler
comments: null
tags:
  - rmm-abuse
  - threat-hunting
  - screenconnect
  - cryptomining
  - rat
  - lotl
  - research
why_read: >-
  The original details the four-layer hunting guidance and the current CL-CRI-1313 delivery chain,
  including the artifacts that signal misuse.
rank: 5
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: glm-5.3
---

Unit 42 observed attackers deploying remote monitoring and management (RMM) clients to obtain the same control as a remote access Trojan, in campaigns from cybercrime to espionage. RMM tools are signed by reputable vendors, their traffic is typically allowed, and they behave identically whether an IT team or an attacker operates them. This makes abuse hard to detect, and it spares attackers the cost of building and maintaining a custom RAT. Two intrusion sets from 2026 telemetry show the pattern.

The first, tracked as CL-CRI-1313, is a fake-download scheme active since January 2026 that has infected hundreds of victims globally. It uses more than 100 look-alike domains impersonating about 40 popular utilities to silently install a rogue ScreenConnect client, which masquerades as Microsoft Visual C++ runtime tools and drops ZIP archives into temporary directories. That client deploys Digger, a previously unknown RAT that manages cryptominers and steals credentials. The second, CL-UNK-1332, compromised a government web server in Southeast Asia and installed an RMM client as a fallback channel.

No single artifact distinguishes misuse from routine administration, so Unit 42 evaluated both intrusions against a four-layer hunting model covering context, delivery, hiding and impact. Context asks whether the tool is expected on that host, for that user, in that organisation. Delivery covers where the tool came from and how it was installed. Hiding examines how it is disguised or kept out of sight. Impact looks at what happened after the tool connected. An isolated anomaly on one layer is common, but simultaneous anomalies across layers rarely are.

Unit 42 found no evidence of a new vulnerability or weakness in the legitimate RMM products involved, and none of the impersonated utilities were compromised or at fault. The CL-CRI-1313 operator has changed its delivery chain, ScreenConnect infrastructure and lures since CERT Orange Polska reported an earlier phase in April 2026, so indicators from that report may be stale.
