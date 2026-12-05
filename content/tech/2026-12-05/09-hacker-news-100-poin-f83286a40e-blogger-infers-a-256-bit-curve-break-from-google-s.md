---
id: f83286a40e
title: >-
  Blogger infers a 256-bit curve break from Google's CA ban and tells readers to rotate SSH and PGP
  keys
original_title: How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519
url: https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-05"
published_at: "2026-12-04T22:28:51.000Z"
authors:
  - lumpa
comments: https://news.ycombinator.com/item?id=50767789
tags:
  - ssh
  - pgp
  - elliptic-curves
  - post-quantum
  - openssh
  - key-management
  - community
why_read: >-
  You get ready-made commands to audit your own SSH and PGP keys, plus the current OpenSSH, GitHub
  and Bitwarden support gaps that limit what you can switch to.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Seth Larson argues that Google's decision to reject root and intermediate CA certificates using ECDSA P-256 after 17 March 2027 is strong evidence of an expensive break of 256-bit elliptic curves. The window is about 100 days and would affect roughly 25% of web traffic. The inference is his own. The post does not cite a stated reason from Google.

He suggests replacing long-lived SSH and PGP keys on P-256, Ed25519 or Curve25519 within three months, though not as an emergency. He gives grep pipelines over ssh-add -L and gpg -k to find affected keys. His own SSH key was Ed25519. His PGP key was RSA-4096, which he treats as no concern today.

Quantum-safe options are not usable yet. Ubuntu 26.04.1 ships OpenSSH 10.2p1, while mldsa44-ed25519 support arrives in 10.6p2. GitHub does not support ML-DSA for SSH, which is still an IETF draft. His interim advice is a P-384 or RSA-4096 key, then re-rotating once hybrid keys are supported.

There are practical snags. OpenSSH ignores -b for ECDSA-SK, Ed25519 and Ed25519-SK keys, so a hardware-backed key may not end up as P-384. Bitwarden supports only Ed25519 and RSA SSH keys. After switching, remove the old public key from services and from the agent.
