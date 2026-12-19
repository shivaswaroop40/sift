---
id: 9ed3679eff
title: 1Password autofill side-channel still leaks email addresses on default settings
original_title: Side-channel attack could leak 1Password vault data to any site
url: >-
  https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-19"
published_at: "2026-12-18T19:54:51.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - 1password
  - side-channel
  - browser-extension
  - password-manager
  - autofill
  - vulnerability
  - news
why_read: >-
  The original explains the menu-height side-channel mechanism, the partial fixes, and the settings
  change that stops the email leak.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A side-channel in the 1Password browser extension for Chromium-based browsers can leak names, email addresses, and the first and last four digits of saved credit cards to any website while the vault is unlocked. Oren Yomtov of Terra reported the issue in October via HackerOne. The attack measures the height of the autofill menu as the extension filters suggestions, reconstructing data one character at a time in 15 to 30 seconds.

1Password fixed the card digit leak in extension version 8.12.48.25 and the name leak in 8.12.50.20. Email addresses still leak on default settings, because the extension keeps the menu's dynamic filtering and enables email and username suggestions by default. Version 8.12.50.20 added an optional setting to disable email and username matching in autofill, which Yomtov recommends turning off to eliminate the attack.

The claim is not fully verified. BleepingComputer tested the researcher's demo page on Chrome and Edge with a vault of up to 10 logins and all suggestion options active, and no data leaked. The reason is unclear. During testing, 1Password stopped responding for 25 seconds, and the demo logged 26 recovery attempts on Edge and 12 on Chrome.
