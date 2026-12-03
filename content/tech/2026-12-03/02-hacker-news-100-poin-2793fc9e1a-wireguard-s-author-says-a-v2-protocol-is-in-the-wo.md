---
id: 2793fc9e1a
title: >-
  WireGuard's author says a v2 protocol is in the works as AI maths advances threaten asymmetric
  crypto
original_title: Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth
url: https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-03"
published_at: "2026-12-02T21:26:00.000Z"
authors:
  - cpach
comments: https://news.ycombinator.com/item?id=50736464
tags:
  - wireguard
  - post-quantum
  - cryptography
  - vpn
  - networking
  - community
why_read: >-
  You get the author's own wording on the interim pre-shared key advice and his candid view of how
  hard a post-quantum WireGuard will be.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Jason Donenfeld posted to the WireGuard mailing list to say the project is aware of recent chatter about AI-driven mathematical advances that might affect cryptographic security. He says he has begun investigating a WireGuard v2 protocol. He stresses this is not an invitation to design it in a mailing list thread. It is notice that work is under way.

For now he points to the existing 256-bit pre-shared key option. If a key can be shared securely offline, security rests on the 256-bit ChaCha20 key and not on any asymmetric primitive. Where that is not possible, operators can run post-quantum key exchanges, or several combined, inside an established tunnel. The result then goes into the pre-shared key slot. He believes some VPN providers already do this.

This matters if you run WireGuard meshes or site-to-site links. There is a mitigation available today with no protocol change, though it needs key distribution you may not have. The post gives no timeline or design for v2, and no details of the AI advances. It links only to an NSA press release on moving to post-quantum cryptography.

Donenfeld is frank about the difficulty. He says it will be challenging to keep WireGuard's current properties with today's post-quantum primitives. He describes elliptic curve cryptography as an ergonomic sweet spot that the project will have to move on from. The protocol's versioned crypto design is meant to make that change possible.
