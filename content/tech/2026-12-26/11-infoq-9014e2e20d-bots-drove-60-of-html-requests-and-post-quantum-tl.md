---
id: 9014e2e20d
title: Bots drove 60% of HTML requests and post-quantum TLS hit 73% on Cloudflare's network
original_title: "Cloudflare Radar 2026: Bots Outnumber Humans, Claude Tops Agentic Requests, and PQ-TLS Reaches 73%"
url: >-
  https://www.infoq.com/news/2026/12/cloudflare-radar-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-26"
published_at: "2026-12-26T07:07:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - cloudflare
  - bots
  - web-traffic
  - post-quantum
  - crawlers
  - routing-security
  - news
why_read: >-
  The original adds interactive charts, country-level breakdowns and per-metric methodology across
  crawler, encryption, outage and connectivity data.
rank: 11
interest_score: 5.7
depth_score: 6
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Cloudflare's Radar 2026 review reports that bots accounted for roughly 60% of all HTML requests across its network this year. On a set of sites with stable traffic, automated requests grew 94% between January and November, while human requests grew 27%. Search crawlers tripled to about 19% of verified bot traffic by November, excluding Googlebot. AI training crawlers held near 18%, after peaking at 25.5% in August.

The shift matters for capacity planning, rate limiting and robots policy. AI training crawlers now rival search crawlers in volume, and Google's share of self-identifying crawler traffic fell from 37% in January to 26% in November as OpenAI and Apple bots grew. Real-time AI agents, which fetch a page because someone asked a question, remain just 1% of verified bot requests. Claude overtook ChatGPT in September and averaged 50% of agent requests in Q4.

Infrastructure security saw real adoption. Post-quantum key agreement now protects 73% of human HTTPS connections to Cloudflare, up from about 60% at the start of the year. ROAs cover 70% of IPv4 routes, and ASPA deployments grew by a factor of roughly 50. Outages mostly had causes outside network engineering. Of 137 tracked, 102 came from power grid failures, war and government-directed shutdowns rather than network faults.

All figures describe Cloudflare's network rather than the public internet as a whole. The metrics use different time windows, such as January to November for crawler share and Q4 averages for agent requests, so they should not be compared directly. The Search category excludes Googlebot, which explains why its share differs from the AI training figure.
