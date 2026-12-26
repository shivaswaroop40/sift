---
id: 52f2b5658e
title: NixOS user reports finding a backdoor disguised as an update service
original_title: Found a backdoor on my NixOS laptop
url: >-
  https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-26"
published_at: "2026-12-25T14:59:10.000Z"
authors:
  - aendruk
comments: https://news.ycombinator.com/item?id=51050196
tags:
  - nixos
  - security
  - backdoor
  - linux
  - malware
  - community
why_read: >-
  You get the user's own account of how the backdoor was found and disguised, plus community
  scrutiny in the replies.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A NixOS user has reported finding a backdoor on their laptop, disguised as a Nix update service, in a post on the project's Discourse forum. The claim drew wide attention. The Hacker News discussion reached 608 points and 475 comments. The forum post is the primary source, and the Hacker News thread carries the wider reaction.

For anyone running NixOS, a rogue unit posing as an updater is a persistence trick that blends into routine system activity. Update services run on a schedule, are expected by the user, and are rarely inspected. If the report holds, it is a reminder that declarative configuration only helps if someone reads what is actually declared.

The text available here is thin. It gives the post title and its reception, but not the indicators of compromise, how the backdoor was found, or any response from NixOS maintainers. Treat it as a single user report until the thread or the project confirms the details.
