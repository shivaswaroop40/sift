---
id: 2a3d039e4a
title: Retry storms from bots and custom clients slow Discord's outage recovery
original_title: "Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong"
url: https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong
source: Lobsters
kind: community
section: systems
date: "2026-12-19"
published_at: "2026-12-18T13:07:48.000Z"
authors:
  - discord.com via eatonphil
  - discord.com via eatonphil
comments: https://lobste.rs/s/fqd4br/shed_load_how_discord_sheds_right_traffic
tags:
  - discord
  - load-shedding
  - retries
  - backoff
  - reliability
  - community
why_read: Discord's own account of retry storms during incidents and how it picks which traffic to shed.
rank: 3
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Discord engineering has written up how it handles load shedding during outages. The setup it describes is familiar. Availability sits at 80% and falling. A thundering herd builds as clients retry. Most respect backoff headers, but some features run custom retry logic and many bot callers ignore backoffs entirely. Millions of clients then retry continuously, and recovering services keep falling over while caches refill and pods scale up.

The point for anyone running a public API is that recovery generates its own load. Backoff headers only work when callers honour them, and bot traffic often does not. A bad deploy, a hot shard or a database operation can each start the spiral, and retries then stop services from getting healthy. Shedding traffic, and shedding the right traffic, becomes the recovery tool.

The excerpt available here covers the incident framing, not the mechanism. It lists the usual suspects, a bad rollout, a database operation, a hot shard, a datacenter power loss, but stops before explaining how Discord decides which traffic to drop. The design details sit in the full post.
