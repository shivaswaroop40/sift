---
id: 8560bb7bb9
title: Python script checks for local traces of Claude Desktop's device-check module
original_title: Check if Claude Desktop's hidden device check ran on your computer
url: https://github.com/LayoutXML/Umber-Finch-check
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-29"
published_at: "2026-12-28T20:36:56.000Z"
authors:
  - prototo3
comments: https://news.ycombinator.com/item?id=51093851
tags:
  - claude-desktop
  - anthropic
  - privacy
  - forensics
  - python
  - community
why_read: >-
  You get the exact files, log lines, version ranges and interpretation limits needed to audit a
  desktop installation without running the old app.
rank: 10
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: kimi-k3
---

The umber-finch-check Python script examines Claude Desktop’s local records and logs for traces of the encrypted Umber Finch module. The module shipped in several desktop releases between 15 and 28 December 2026. Anthropic’s servers could activate it after sign-in, allowing it to collect computer details. An Anthropic engineer described it as a test on some accounts to catch account farms and resellers, said it did not read chats, and said it had been turned off. Release 20.3155.2 removed it.

For anyone assessing an affected installation, the script classifies evidence as no trace, started, activated, or report accepted by the server. It also lists affected versions found in logs and when they appeared. It requires Python 3.9 or newer, only reads files, and makes no network requests. The check applies only to Claude Desktop. Installations using solely Claude Code in a terminal have nothing for this script to inspect.

Absence of evidence is not conclusive. Logs rotate, records can be deleted, and missing later files do not rule out a report. The author inferred the artefacts’ meanings by reading six macOS builds rather than running them, and has not audited affected Windows or Linux code. Reports from macOS and Windows users say the script found runs, but the author could not independently verify them. The tool cannot reveal report contents, and Windows release 20.5529.0 is also reported to contain the module.
