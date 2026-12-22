---
id: f0d2d93950
title: Agentic attack frameworks overtake Cobalt Strike as internet detections rise 113%
original_title: "Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks"
url: https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-22"
published_at: "2026-12-21T22:15:05.000Z"
authors:
  - Madeline Carpenter
comments: null
tags:
  - agentic-ai
  - attack-frameworks
  - artex
  - detection
  - threat-intelligence
  - research
why_read: >-
  You get Unit 42's platform-by-platform comparison of agentic attack frameworks, their detection
  fingerprints, and tactical guidance for intercepting them.
rank: 5
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Unit 42 reports that agentic offensive frameworks, which use AI agents to plan and run multi-stage attacks with limited human intervention, have supplanted Cobalt Strike and Sliver as the attack platform of choice. Cortex Xpanse scans show a 113% rise in detectable AOF platforms between October and December 2026, from an average of 4,000 detections per day in the first half of October to about 8,300 in the first half of December. Unit 42 tracks 38 unique platforms, led by ARTEX and its variants, CyberStrikeAI and PentAGI.

Each platform performs similar actions with a distinct detection fingerprint, so defenders need to understand both shared behaviours and architectural differences. Shared traits include concurrent activity across systems, tool chaining and iterative execution. Unit 42 advises assuming multiple footholds, correlating sequential tool activity and failed attempts, and hunting for the transition from service discovery to vulnerability-specific probing. Existing exploit, credential abuse, exfiltration, endpoint and network detections remain relevant after exploitation.

The platforms differ in ways that shape telemetry hunting. ARTEX runs hierarchical agents with a shared knowledge graph and centralised planning. HexStrike AI connects LLMs to 150 or more offensive tools through model context protocol. PentAGI uses specialised agents with persistent memory in containers. Unit 42 adds two caveats. The platforms remain detectable for now. Not every attack is fully autonomous or follows a consistent cadence, since a human still sets the initial tasking and may supply exploit skill files, though those are not required for compromise.
