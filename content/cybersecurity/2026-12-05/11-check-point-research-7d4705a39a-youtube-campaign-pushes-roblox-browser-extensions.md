---
id: 7d4705a39a
title: YouTube campaign pushes Roblox browser extensions that steal cookies and credentials
original_title: "Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players"
url: >-
  https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/
source: Check Point Research
kind: research
section: threat-research
date: "2026-12-05"
published_at: "2026-12-04T14:00:48.000Z"
authors:
  - stcpresearch
comments: null
tags:
  - infostealer
  - browser-extensions
  - youtube
  - roblox
  - session-cookies
  - channel-hijacking
  - research
why_read: >-
  The report gives the extension capabilities, the channel hijack method and domain rotation
  pattern, useful for building detections and policies on sideloaded extensions.
rank: 11
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Check Point Research found 1,075 YouTube videos across 334 channels, with 3.57 million views, promoting Chrome extensions for Roblox players. The lures include multi-account tools, shaders and game or clothing copiers. Every extension analysed steals data, and most are full infostealers. The first videos appeared in January 2026, and numbers rose sharply from May.

Capabilities vary by sample. Some take only Roblox cookies. Others take session cookies for email, social, financial and AI services such as ChatGPT, Claude, Gemini, DeepSeek and Kimi. The strongest samples also take Discord tokens, Telegram Web sessions, form logins, payment card data, clipboard text and browsing history. Some keep a C2 channel for remote control of browser functions.

Victims install the extension by enabling Developer mode and dragging an archive onto the extensions page. This skips Chrome Web Store review. Most samples reportedly evade antivirus. At least some extensions provide the advertised features. One variant adds a collector for cookies from other browsers and downloads a native payload.

Distribution relies on hijacked channels, which carried 392 of the videos. One owner said phishing, a fake paid-review offer and a Google sign-in, cost them their account. Operators rotate lure domains when they are flagged. An accidentally packaged AGENTS.md file suggests AI-assisted development, though the source treats that as a suggestion.
