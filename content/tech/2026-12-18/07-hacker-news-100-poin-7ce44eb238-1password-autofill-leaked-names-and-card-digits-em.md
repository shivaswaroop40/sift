---
id: 7ce44eb238
title: 1Password autofill leaked names and card digits; emails still leak by default
original_title: 1Password autofill leaked name, email and partial card numbers
url: https://www.terra.security/blog/1leak-1password-autofill-leak
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-18"
published_at: "2026-12-17T17:43:42.000Z"
authors:
  - mkmk
comments: https://news.ycombinator.com/item?id=50939439
tags:
  - 1password
  - autofill
  - browser-extension
  - password-manager
  - side-channel
  - security
  - community
why_read: >-
  The original explains the hit-testing trick, the disclosure timeline and the exact settings to
  change, plus a demo page to test what your vault still leaks.
rank: 7
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Terra Security found that 1Password's autofill menu leaked a user's full name, email addresses and the first and last four digits of every saved card to any web page visited while the vault was unlocked. The page could do all of it in the background, with its field and the 1Password menu hidden. Card digits were fixed in extension version 8.12.48.25 and names in 8.12.50.20. Email addresses still leak on default settings.

The closed shadow root keeps the menu's contents unreadable, but the page can measure how tall the menu is by hit-testing points below the field. 1Password filters entries as you type, so the page writes a guess into its own input and checks whether the menu survives. If it does, something saved contains that guess. Each try takes one frame. On the researchers' vault, card digits for three cards took about 15 seconds, and a full email address under 30.

1Password first said matching on names and emails helps people find the right entry, and chose to accept the residual exposure. It then removed name matching and added a setting for emails and usernames, which ships on by default under Settings, Autofill & save, Suggestions. Its clickjacking advisory states no webpage can directly access your information without interacting with the autofill element. The researchers' page reads the data with no interaction at all.
