---
id: e3fadaab12
title: CryRaster hides 64 MB CryBound RAT installer in npm package's SVG logo
original_title: CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo
url: https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-29"
published_at: "2026-12-28T16:04:50.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - npm
  - supply-chain
  - malware
  - rat
  - windows
  - news
why_read: >-
  SafeDep's disclosure gives the campaign detail behind CryRaster and its split-package delivery of
  the CryBound RAT installer.
rank: 4
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

SafeDep has disclosed a malware campaign it calls CryRaster. Three npm packages worked together to deliver a Windows remote access trojan named CryBound. The payload was a 64 MB Windows installer hidden inside an SVG logo file in one of the packages. npm has since removed all three packages from the registry.

The kit is split across the three packages so that no single package detonates the attack. That split defeats review of any one package in isolation, because each looks harmless on its own. Scanning for malicious install scripts or suspicious code will miss a payload stashed in an image asset. Package assets, not just scripts, are a delivery vector worth checking.

The disclosure is early and the public detail is thin. The write-up does not name the three packages or explain how the installer is invoked once it is extracted from the logo file. Treat the execution chain as incomplete until further detail appears.
