---
id: 3cf1219b88
title: Mastodon admin runs app tier on Arm MTE hardware to blunt memory-safety exploits
original_title: Memory Tagging Extension (MTE) exploit mitigation for Mastodon
url: https://yawn.net/blog/mte-for-mastodon/
source: Lobsters
kind: community
section: security
date: "2026-11-29"
published_at: "2026-11-28T19:57:07.000Z"
authors:
  - yawn.net via lattera
  - yawn.net via lattera
comments: https://lobste.rs/s/r2bzy3/memory_tagging_extension_mte_exploit
tags:
  - mte
  - arm
  - mastodon
  - memory-safety
  - exploit-mitigation
  - self-hosting
  - community
why_read: >-
  You get a concrete example of MTE on a real self-hosted Rails stack, including which services were
  tagged and, in the full post, the measured cost.
rank: 3
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

A security engineer who hosts gay.amsterdam, disobey.net and a test instance, cyber.cafe, has moved the Mastodon application tier onto a Radxa Orion O6 board. The board uses Armv9.2 cores with Memory Tagging Extension enabled as an opt-in BIOS feature. Puma, Sidekiq, libvips, ffmpeg, Node.js streaming, Redis and Tor bridges run there.

PostgreSQL, Elasticsearch and media storage stay in a Proxmox x86_64 VM with no MTE. The board reaches the VM over 10G LAN through a WireGuard tunnel. Updates go to cyber.cafe first, then gay.amsterdam, then disobey.net. The author calls it a proof of concept.

MTE splits memory into 16-byte granules, each with a 4-bit tag, and the pointer carries a matching tag. A mismatch on access crashes the program. That catches buffer overflows and many use-after-frees, though only probabilistically, since 16 values means collisions are possible.

The source text is truncated. The contents list promises performance cost figures, kernel limits on this board, and comparisons with CFI, CHERI, Apple's and Google's MTE use. None of that is in the excerpt, so the claims on overhead and coverage cannot be assessed here.
