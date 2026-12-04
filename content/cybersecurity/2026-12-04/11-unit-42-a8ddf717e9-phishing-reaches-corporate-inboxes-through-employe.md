---
id: a8ddf717e9
title: Phishing reaches corporate inboxes through employees' personal email redirect rules, Unit 42 finds
original_title: The Risk of Consumer-to-Corporate Re-Sent Emails
url: https://unit42.paloaltonetworks.com/resent-email-phishing-bypass/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-04"
published_at: "2026-12-03T23:00:13.000Z"
authors:
  - Roni Yehanov
comments: null
tags:
  - phishing
  - email-security
  - resent-headers
  - secure-email-gateway
  - ai-security
  - unit-42
  - research
why_read: >-
  The original explains how Resent-* headers work, with figures and a gateway bypass analysis, so
  you can judge whether to hunt for these headers in your own mail.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Unit 42 examined 37 organisations and found more than 7,000 re-sent emails. Of these, 380 contained hidden text elements linked to common phishing tactics. About 90% of those phishing emails passed corporate secure email gateways and reached inboxes directly.

The route is an employee-configured redirect on a personal account, such as Outlook's "Redirect to" option. Redirecting adds Resent-* headers (Resent-From, Resent-To, Resent-Date) but keeps the original From, To, Subject and Date. There is no forwarded label, and replies go to the attacker.

This is a personal account setting, not a corporate policy, so it applies whichever email service the enterprise uses. Unit 42 assesses that gateways miss these messages because many filters rely on reputation and authentication signals such as sender IP and authentication results, which the relay preserves. It admits it cannot state how every third-party gateway scores mail.

Unit 42 also warns that AI assistants and workflows may ingest lures sitting in dormant inboxes without human action. Hidden benign text may help payloads past AI tools that check context and language. This is the vendor's assessment, and the excerpt is truncated before any detection advice.
