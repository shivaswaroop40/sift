---
id: d29826a88d
title: Microsoft will disable Exchange Online SMTP basic auth by default in late January 2027
original_title: Microsoft to disable Exchange Online basic auth by default in January
url: >-
  https://www.bleepingcomputer.com/news/microsoft/microsoft-will-disable-exchange-online-basic-auth-in-january/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-29"
published_at: "2026-12-28T14:39:18.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - exchange-online
  - basic-auth
  - smtp-auth
  - oauth
  - password-spray
  - news
why_read: >-
  You get Microsoft's rollout dates, the 50-mailbox exemption limit, and the attack statistics
  behind the change.
rank: 9
interest_score: 6
depth_score: 5
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Microsoft will disable SMTP basic authentication for Exchange Online by default in late January 2027. New tenants will support OAuth only. Existing tenants can re-enable basic auth until mid-March 2027, and a self-service option lets customers exempt up to 50 mailboxes until March 31, 2027. Microsoft will announce the final removal date in the second half of 2027.

Basic auth sends credentials in plain text, exposing tenants to password spray, credential stuffing, and man-in-the-middle attacks. Modern authentication replaces it with OAuth access tokens that cannot be reused against resources other than those they were issued for. Microsoft's research found more than 99 percent of password spray attacks and over 97 percent of credential stuffing attacks leverage legacy authentication, and tenants that disabled it saw 67 percent fewer compromises.

Microsoft warned that customers whose mail flow breaks cannot raise an urgent escalation, because this is a planned change and blocked messages are by design. The company has already disabled basic auth in millions of tenants that were not using it. It has issued reminders since September 2019, and CISA has separately urged organisations to abandon legacy auth.
