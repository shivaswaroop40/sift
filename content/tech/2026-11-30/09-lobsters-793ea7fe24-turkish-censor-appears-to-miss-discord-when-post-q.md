---
id: 793ea7fe24
title: Turkish censor appears to miss Discord when post-quantum TLS pushes ClientHello across packets
original_title: Post-quantum cryptography is breaking government censors
url: https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors
source: Lobsters
kind: community
section: security
date: "2026-11-30"
published_at: "2026-11-29T17:12:33.000Z"
authors:
  - xetera.dev by xetera
  - xetera.dev by xetera
comments: https://lobste.rs/s/jjotej/post_quantum_cryptography_is_breaking
tags:
  - censorship
  - dpi
  - tls
  - post-quantum
  - turkey
  - networking
  - community
why_read: >-
  You get a clear, fingerprint-level account of how DNS and SNI-based censorship works, and a hint
  that larger ClientHello records may be defeating it, though the excerpt stops short of the
  evidence.
rank: 9
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: claude-sonnet-5-5
---

The author has used a self-hosted Amnezia VPN since Discord was banned in Turkey in 2024. When he switched it off, Discord and Roblox would sometimes load anyway, then fail on the next refresh. He first blamed race conditions in overloaded middleboxes. The text supplied is truncated before it gives the real explanation, though the title points to post-quantum cryptography.

The article lays out how Turkey blocks sites. DNS poisoning came first. ISPs then hijacked traffic sent to 8.8.8.8 and returned fake answers. Government-controlled ISPs reportedly acquired PacketLogic DPI devices by 2018. Superonline's injected resets carry the TCP window of 32120 that Citizen Lab fingerprinted, though the hardcoded IP ID of 13330 now looks random.

DPI censors must parse IP, TCP and TLS at line rate without letting traffic slip through. They read the plaintext Server Name Indication in the TLS ClientHello and reset connections to blocked domains. ECH encrypts this, but the author says it helps mainly for hosts fronting many sites, such as Cloudflare. China and Iran already block it.
