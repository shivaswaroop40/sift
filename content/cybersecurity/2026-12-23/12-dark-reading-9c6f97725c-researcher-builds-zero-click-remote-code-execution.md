---
id: 9c6f97725c
title: Researcher builds zero-click remote code execution chain in Google Messages
original_title: Zero-Click RCE Chain Opens Devices to Takeover via Google Messages
url: https://www.darkreading.com/mobile-security/zero-click-rce-chain-devices-takeover-google-messages
source: Dark Reading
kind: news
section: vulnerabilities
date: "2026-12-23"
published_at: "2026-12-22T19:22:06.000Z"
authors:
  - Alexander Culafi
comments: null
tags:
  - zero-click
  - rce
  - google-messages
  - path-traversal
  - mobile-security
  - news
why_read: >-
  The article sets out how a path traversal flaw and other Google Messages issues were combined into
  a working zero-click exploit chain.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A researcher has demonstrated a zero-click remote code execution chain in Google Messages. The attack combined a path traversal flaw with several other issues in the app to run code on a target device. No user interaction was required, so the owner did not need to open a message or tap a link for the takeover to succeed.

Zero-click chains matter because they remove the user from the attack path entirely. Awareness training and careful clicking offer no protection. Defenders should treat messaging apps as internet-facing attack surface and push Google Messages updates to managed devices quickly. No affected versions, patch status, or disclosure timeline are given, so treat this as a researcher demonstration rather than a confirmed in-the-wild technique.
