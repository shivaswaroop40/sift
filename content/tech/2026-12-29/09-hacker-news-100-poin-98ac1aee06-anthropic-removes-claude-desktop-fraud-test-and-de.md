---
id: 98ac1aee06
title: Anthropic removes Claude Desktop fraud test and deletes the device data it collected
original_title: Removing a fraud prevention test from Claude
url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-29"
published_at: "2026-12-29T01:18:53.000Z"
authors:
  - matthieu_bl
comments: https://news.ycombinator.com/item?id=51097445
tags:
  - anthropic
  - claude
  - telemetry
  - privacy
  - fingerprinting
  - community
why_read: >-
  The support article lists exactly what was collected, which app versions strip the code, and what
  the Umber Finch file on your disk means.
rank: 9
interest_score: 7
depth_score: 5
novelty_score: 9
utility_score: 7
scored: true
model: glm-5.3
---

Anthropic has ended a fraud prevention test that ran in Claude Desktop from 15 to 27 December and reached fewer than 10% of Free, Pro, Max and Ultra accounts. The test collected hashed machine IDs, hardware serial numbers, TPM public keys, hardware specs, OS version, disk encryption and antivirus status, VPN or proxy use, and region settings. It never ran on Team, Enterprise or API accounts, or on Claude Code. Anthropic is deleting the collected data and has shipped updates that remove the code.

Anthropic admits the client code was broader than the test required and could have allowed access to data it did not collect. That gap between what shipped code permits and what was actually gathered is the notable admission. Personal plans on work devices were included, so the telemetry ran on managed hardware. The test was a response to a spike in bulk fake account creation and reselling to banned users or unsupported regions.

Removing the code needs an app update. Version 20.3155.2 on the stable channel, 20.9373.0 or higher on latest, and 19.39161.8 or higher on staggered carry the fix. Linux users who installed with apt must upgrade manually. The iOS and Android apps contained similar code, now switched off, with removal pending in upcoming updates. Data is deleted except where Anthropic is legally required to keep it. A file named Umber Finch on disk does not mean data was collected; it was created before any collection began.
