---
id: 9086c127c3
title: Microsoft's own servers authenticated phishing emails spoofing 101 brands
original_title: Attackers got Microsoft’s own servers to vouch for phishing emails spoofing over 100 brands
url: https://www.helpnetsecurity.com/2026/12/15/microsoft-365-softseal-spoofing-phishing/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-16"
published_at: "2026-12-15T12:31:29.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - phishing
  - email-security
  - microsoft-365
  - spoofing
  - dmarc
  - arc
  - news
why_read: >-
  The original details the SoftSeal chain, the brands and volumes involved, Microsoft's ADV260002
  response, and the DKIM and DMARC steps it recommends.
rank: 3
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Guardio Labs has documented a technique, named SoftSeal, in which attackers used standard Microsoft 365 features to send phishing emails impersonating 101 brands that passed SPF, DMARC and ARC checks. The setup needed only a free Microsoft 365 account and disposable domains. Guardio counted more than 50,000 such emails in its own visibility and estimates tens of millions worldwide, reaching over 10 million users. Brands used as bait included GitHub, Cisco, Accenture, Hilton, American Airlines and UBS.

Every spoofed brand had configured email authentication correctly, and it did not help. Any domain whose SPF record includes spf.protection.outlook.com was exposed, which Guardio estimates covers about one in six of the world's top 10,000 domains. No cryptography was broken and no brand network was compromised. Each layer simply assumed the one before it had verified ownership. The spoofed brands could not see this traffic in their own Microsoft 365 sending logs, because it came from tenants outside their organizations.

Each message arrived through an on-premises inbound connector carrying a spoofed Received: header with an IP lifted from the target brand's SPF record. Enhanced Filtering for Connectors trusted that header and marked the email spf=pass. Microsoft then cryptographically signed the fake verdict with its ARC seal. The mail left through the shared outbound pool with the Return-Path still set to the brand's domain, so Gmail's SPF and DMARC checks passed and the emails landed in inboxes without warning.

Guardio reported the issue on 9 November. Microsoft confirmed it on 5 December, shipped an out-of-band fix the next day, and published advisory ADV260002 on 10 December. A containment rule in Defender for Office 365 now makes matching mail fail authentication at the receiving end, with no customer action needed. Microsoft found no evidence of unauthorized access to tenants, mailboxes or data, and recommends DKIM for every sending domain and subdomain, with DMARC moved to quarantine or reject.
