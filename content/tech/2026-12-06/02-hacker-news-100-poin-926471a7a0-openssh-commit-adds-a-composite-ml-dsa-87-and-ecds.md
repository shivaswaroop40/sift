---
id: 926471a7a0
title: OpenSSH commit adds a composite ML-DSA 87 and ECDSA P-384 key type
original_title: OpenSSH adds support for composite ML-DSA 87 / ECDSA p384
url: https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-06"
published_at: "2026-12-06T05:37:18.000Z"
authors:
  - weeha
comments: https://news.ycombinator.com/item?id=50781297
tags:
  - openssh
  - post-quantum
  - ml-dsa
  - ecdsa
  - cryptography
  - ssh
  - community
why_read: >-
  The diff shows exactly which parts of OpenSSH need to change to carry a new composite signature
  type, from key loading to agent handling and default paths.
rank: 2
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

A commit to openssh-portable adds a new key type that combines ML-DSA 87, a post-quantum signature scheme, with ECDSA on the P-384 curve. It adds a new source file, ssh-mldsa-ecdsa.c, and enables the previously disabled ML-DSA 87 code in libcrux-mlkem-mldsa.c by removing an #if 0 guard.

The key is wired into the rest of the tooling. There are new default paths, ssh_host_mldsa87_p384_key for hosts and id_mldsa87_p384 for users. Both ssh and sshd now try these files by default. ssh-add and the agent code accept the key and its certificate variant. The commit touches ssh-keygen, ssh-keyscan and ssh-keysign too, though the source text cuts off before those diffs.
