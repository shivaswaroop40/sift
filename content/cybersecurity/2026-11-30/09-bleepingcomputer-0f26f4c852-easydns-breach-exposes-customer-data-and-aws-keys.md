---
id: 0f26f4c852
title: easyDNS breach exposes customer data and AWS keys after attack via internal monitoring system
original_title: easyDNS data breach exposes customer personal info, AWS keys
url: >-
  https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/
source: BleepingComputer
kind: news
section: incidents
date: "2026-11-30"
published_at: "2026-11-30T08:53:56.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - data-breach
  - easydns
  - aws-keys
  - dns
  - password-hashing
  - credential-rotation
  - news
why_read: >-
  The original gives the timeline, the exact data fields exposed and the remediation steps easyDNS
  is asking customers to take, including key rotation.
rank: 9
interest_score: 6
depth_score: 4
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Canadian registrar easyDNS says attackers breached its AWS account and stole customer data and AWS keys. CEO Mark Jeftovic said the attacker got in on 25 November through an internal monitoring system that allowed commands to be run on a number of servers. The company detected the breach on 26 November after customers reported unauthorised use of their AWS keys.

The attacker copied customer database tables and read AWS API keys. Exposed data varies by customer and may include names, contact details and limited billing information. It also includes SHA256 email password hashes for 28,941 easyMail mailboxes and a legacy file of 6,413 outbound SMTP passwords for inactive accounts. The hashes were not salted, so cracking is easier.

easyDNS notified about 550 customers whose BYOK keys, around 600 in total, plus 150 sub-account keys were affected, on 26 November. It told about 100,000 active users the next day. It says credit card numbers, easyDNS account passwords and REST API keys were not taken. It is forcing password resets and urging customers to rotate stored AWS keys.
