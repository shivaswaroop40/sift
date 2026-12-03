---
id: cd5cfcf9bf
title: Filippo Valsorda reads NSA advisory as a warning that 256-bit elliptic curves are weakened
original_title: What to Make of the NSA Advisory
url: https://words.filippo.io/nsa-advisory/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-03"
published_at: "2026-12-02T19:24:41.000Z"
authors:
  - jvdheyden
comments: https://news.ycombinator.com/item?id=50734452
tags:
  - post-quantum
  - nsa
  - cryptography
  - ml-kem
  - elliptic-curves
  - tls
  - community
why_read: >-
  You get a line-by-line reading of the NSA wording from a cryptography engineer, plus the concrete
  steps he is taking on key exchange and authentication.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

The NSA has advised an immediate move to post-quantum cryptography. Filippo Valsorda reads the advisory closely and argues it implies 256-bit elliptic curves (P-256, X25519, Ed25519) are likely broken or much weaker. He says RSA and P-384 are acceptable only as stopgaps, and ML-KEM and ML-DSA are the target.

His evidence is indirect. The inventory list flags EdDSA and curves other than P-384 or P-521, and pairing-based cryptography, which mostly uses ~256-bit groups. RSA is not flagged. The trigger was a disclosure from AI companies, which he takes to mean a classical attack, since no quantum progress is mentioned.

The NSA also now explicitly allows the X25519MLKEM768 hybrid key exchange, against its earlier stance, because it is widely available. For roots, it suggests RSA 3072 or P-384, with 2048 where legacy support requires it. The NSA's public line is that the advances are not an immediate and widespread threat.

This is one practitioner's interpretation, not a statement from the NSA. The advisory does not name the attack or the curves. Valsorda calls the post hastily drafted, and the source text is cut off before his full recommendations.
