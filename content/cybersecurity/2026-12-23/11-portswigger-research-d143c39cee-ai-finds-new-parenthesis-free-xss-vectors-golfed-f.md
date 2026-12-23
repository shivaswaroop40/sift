---
id: d143c39cee
title: AI finds new parenthesis-free XSS vectors, golfed from 127 to 66 characters
original_title: XSS golfing with AI
url: https://portswigger.net/research/xss-golfing-with-ai
source: PortSwigger Research
kind: research
section: threat-research
date: "2026-12-23"
published_at: "2026-12-22T13:55:03.000Z"
authors: []
comments: null
tags:
  - xss
  - javascript
  - filter-bypass
  - symbol-dispose
  - ai
  - research
why_read: >-
  The original shows every working vector, the prompts that produced them, and the JavaScript
  mechanics behind each reduction.
rank: 11
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Gareth Heyes of PortSwigger used ChatGPT and Claude Code to derive new XSS vectors that call alert with an argument but no parentheses. He began from a 127-character vector that abuses JavaScript's new using declaration, which calls Symbol.dispose when a block exits. He finished with a 66-character vector containing no spaces, quotes, parentheses, square brackets, backticks or arrow functions.

These vectors matter to anyone defending with character-based filters. Rules that block parentheses, quotes or brackets to stop function calls will not hold here. The using declaration is a recent language feature that performs an implicit call on block exit, adding attack surface before many defences account for it. The work also shows AI models will iterate on offensive payloads across many small steps, and that safeguards only slowed one model, since the task simply moved to another.

The mechanism is control of string conversion. Disposal calls Symbol.dispose with no arguments, so the early vector triggers a click event and lets the browser pass it to the handler. Swapping the prototype of Event.prototype for an array makes every event convert to a chosen string through Array.prototype.toString. Later vectors drop dispose entirely and use the pageshow event, which fires after load. The supplied text ends before the two tricks behind the final 66-character vector are explained.
