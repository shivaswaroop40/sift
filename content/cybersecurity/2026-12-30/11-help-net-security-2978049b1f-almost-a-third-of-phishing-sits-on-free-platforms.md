---
id: 2978049b1f
title: Almost a third of phishing sits on free platforms, led by Google and Cloudflare
original_title: Phishers favor free services provided by Google and Cloudflare
url: https://www.helpnetsecurity.com/2026/12/30/phisheye-phishing-website-hosting-report/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-30"
published_at: "2026-12-30T06:00:33.000Z"
authors:
  - Anamarija Pogorelec
comments: null
tags:
  - phishing
  - web-hosting
  - cloudflare
  - google
  - certificate-transparency
  - threat-feeds
  - news
why_read: >-
  The full report gives per-service and per-extension counts, brand impersonation figures and each
  feed's coverage numbers.
rank: 11
interest_score: 5.7
depth_score: 5
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

PhishEye analysed 29,300 phishing indicators gathered between 15 July and 20 October 2026. Of these, 9,169 sat on free online platforms, including website builders, hosting, development and storage services, while 19,717 involved domains registered by attackers or compromised websites. Google's services accounted for 3,560 indicators, followed by Cloudflare, Vercel and GitHub Pages, and the four operators covered 83.1% of platform-hosted indicators. Firebase Hosting led individual services with 2,118, ahead of Cloudflare Pages on 1,985.

Free platforms let attackers create sites without buying domains or providing payment details. Subdomains become operational within seconds, carry valid TLS certificates and inherit the reputation of the platform's parent domain. The researchers say this bypasses controls that monitor new domain registrations, so any defence that relies on domain age or parent-domain reputation has a gap. The effect appears in extension rankings, where .app and .dev rank second and third behind .com because platforms issue subdomains under them.

The report also shows how thin single-feed coverage is. Monitoring certificate records through Certificate Transparency and MerkleMap identified 10,656 indicators, mostly domains resembling monitored brands, and can catch suspected phishing domains before their websites go live. At least 97.7% of those indicators were absent from the public feeds used. No public feed covered more than a third of the collected indicators; OpenPhish was the largest at 9,161.

The researchers state the limits clearly. The numbers count unique indicators, not attacks, emails or victims, and separate URLs on the same website count individually. The dataset reflects selected sources and brand-monitoring practices, so it does not represent global phishing activity. Among identifiable public brands, Google led, ahead of Roblox and Facebook/Meta, with Microsoft at 291; email-based rankings tend to place Microsoft first, but those count messages rather than web indicators.
