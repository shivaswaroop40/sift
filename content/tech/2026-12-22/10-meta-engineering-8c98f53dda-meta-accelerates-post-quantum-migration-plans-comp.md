---
id: 8c98f53dda
title: Meta accelerates post-quantum migration, plans completion by end of 2027
original_title: Accelerating Meta’s Migration to Post-Quantum Cryptography
url: >-
  https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/
source: Meta Engineering
kind: blog
section: security
date: "2026-12-22"
published_at: "2026-12-21T17:00:08.000Z"
authors: []
comments: null
tags:
  - post-quantum-cryptography
  - cryptography
  - meta
  - whatsapp
  - crypto-agility
  - security
  - blog
why_read: >-
  The original details Meta's inventory tooling, hybrid defaults for new keys, and its plan for
  migrating signatures and trust systems alongside encryption.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Meta is accelerating its move from classical-only public-key cryptography to hybrid post-quantum protection, with planned mitigations complete by the end of 2027. The trigger is recent AI-assisted cryptanalysis that has reduced the estimated security margins of deployed algorithms. WhatsApp's transport layer already uses hybrid post-quantum protection, and a rollout into its end-to-end encryption has begun. Meta will use NIST-standardized ML-KEM for key establishment and ML-DSA for signatures.

For practitioners, the notable shift is that authentication now gets the same urgency as encryption. A hybrid encrypted connection can still rely on a classical-only certificate, so protecting a key exchange does not protect the identity at the other end. Meta is bringing signature and trust-system migration forward, with particular attention to long-lived hardware trust anchors, certificate authorities, and software signing.

The claimed threat is not immediate. An independent CIRG assessment of Anthropic's lattice research finds the reported quantum attack impractical at current ML-KEM and ML-DSA parameters and recommends continuing migration. Meta's answer is reviewed hybrids plus cryptographic agility, so algorithms can change without rebuilding applications. Algorithm switches run through the same workflow teams already use for key rotation.

The migration is supported by tooling other organisations can copy. A daily inventory scan finds new uses of RSA and elliptic-curve cryptography and turns them into migration tasks for code owners. New asymmetric keys in Meta's internal key store now default to a reviewed hybrid. Systems that cannot switch yet move from P-256 to P-384, which raises the compute cost of classical attacks but is not a long-term solution.
