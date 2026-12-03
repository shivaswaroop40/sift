---
id: 88a57be322
title: Python RAT Neural Override uses an LLM to pick its own attacks every 300 seconds
original_title: >-
  Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target
  SCADA Systems
url: https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-03"
published_at: "2026-12-02T15:00:42.000Z"
authors:
  - Asher Davila
  - Chris Navarrete
  - Doel Santos
comments: null
tags:
  - malware
  - rat
  - llm
  - telegram
  - scada
  - python
  - research
why_read: >-
  The original has the build timeline, the autopilot code walkthrough and the evidence for
  AI-written code, which the excerpt cuts off.
rank: 8
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Unit 42 analysed Neural Override, a Windows Python RAT controlled through Telegram. Its autopilot_loop() runs every 300 seconds, gathers host details and sends them to OpenRouter's free-tier API. The model returns a JSON plan, and execute_plan() runs each step through the same dispatcher used for manual commands. Prompts are in Ukrainian.

Researchers tracked five builds over about a month, growing from eight commands to 61, and up to 92 command tokens in a 214 MB Windows executable. The jump from 19 to 61 capabilities in under 24 hours suggests possible AI-assisted coding. Credentials were never rotated, so the shared Telegram bot token and OpenRouter key allowed pivoting between builds.

The SCADA claim is thin. The code calls an external module, scada_commander.py, which Unit 42 has not found. The framework to trigger attacks exists, but no protocol-level ICS code has been seen. About two-thirds of the codebase either only sends a status message or hands work to the LLM at runtime.

The working parts are real: ransomware, persistence, credential theft and DDoS. For defenders, the notable point is that an attacker need not be present once autopilot is on. Outbound calls to OpenRouter and Telegram from endpoints are worth watching, as is a local DialoGPT-medium fallback.
