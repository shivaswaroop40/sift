---
id: 2e765da8af
title: ZeroTier discloses breach via suspected Legacy Central zero-day
original_title: ZeroTier Discloses Breach Linked to Suspected Zero-Day, Urges Users to Recreate Networks
url: https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html
source: The Hacker News
kind: news
section: incidents
date: "2027-01-01"
published_at: "2026-12-31T15:17:26.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - zerotier
  - breach
  - zero-day
  - supply-chain
  - virtual-networking
  - news
why_read: >-
  The original disclosure sets out the incident timeline, what data was reached, and what ZeroTier
  is asking customers to do next.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

ZeroTier has disclosed a breach in which an attacker gained unauthorised access to its systems using a suspected zero-day in its Legacy Central platform. The intrusion ran from December 18 to 22, 2026, and reached the company's internal network, its databases, limited billing data, and potentially its code repositories. The company has urged users to recreate their networks.

For teams that rely on ZeroTier for virtual networking in production, this is a vendor-side compromise of the control plane rather than a fault in their own environment. Access to databases and billing data suggests customer information may be involved, and the possible reach into code repositories raises supply-chain questions for anything built from or dependent on ZeroTier source.

The detail available so far is thin. The flaw is described only as a suspected zero-day, and the disclosure does not yet specify the mechanism, affected versions, or remediation steps beyond recreating networks. Treat the recommendation to rebuild networks as a signal that existing credentials or network configurations may be compromised.
