---
id: e35e80f617
title: Cloudflare brings its full post-quantum migration forward from 2029 to 2027
original_title: "Project Quantum Leap: Cloudflare will be fully post-quantum in 2027"
url: https://blog.cloudflare.com/project-quantum-leap/
source: Cloudflare Blog
kind: blog
section: security
date: "2026-12-04"
published_at: "2026-12-03T12:13:29.000Z"
authors:
  - JP Aumasson
comments: null
tags:
  - post-quantum
  - cloudflare
  - tls
  - pki
  - merkle-tree-certificates
  - cryptography
  - blog
why_read: >-
  The original gives the dated milestones, the reasoning for authenticating after encrypting, and
  which Cloudflare products already offer post-quantum protection to origins, tunnels and SSH
  access.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Cloudflare says it will make all its products and internal infrastructure post-quantum by the end of 2027, two years earlier than the 2029 target it announced earlier this year. It cites its own risk analysis and a joint NSA, CISA and ONCD statement. The statement says recent advances do not pose an immediate, widespread threat to current cryptography.

The company says 73% of human connections to its network already use post-quantum encryption. Those connections still rely on classical certificates for authentication. The milestones run from internal CA support in 2026, to Merkle Tree Certificate issuance in Q1 2027, to post-quantum JWT, TLS and SSH interfaces in Q2 2027.

Cloudflare separates encryption from authentication. Recorded traffic can be decrypted later, so encryption came first. Breaking authentication later does not expose past conversations, so it could wait. Cloudflare says AI-accelerated research changed that ordering, and that replacing systems across the Internet could take years.

It also plans to require critical vendors to use post-quantum cryptography. It says it cannot do this alone, since most connections involve several parties. The schedule depends on standards bodies, vendors and open-source projects keeping pace. The excerpt is truncated, so the MTC details are incomplete.
