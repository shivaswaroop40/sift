---
id: c7acddaa38
title: NCSC CTO confirms undisclosed cryptography discovery is valid but poses no immediate threat
original_title: >-
  CTO at UK cyber-agency: There IS an undisclosed issue with current cryptography, but no immediate
  threat
url: >-
  https://www.theregister.com/security/2026/12/03/cto-at-uk-cyber-agency-there-is-an-undisclosed-issue-with-current-cryptography-but-no-immediate-threat/5314346
source: The Register
kind: news
section: security
date: "2026-12-04"
published_at: "2026-12-03T16:33:38.000Z"
authors:
  - Connor Jones
comments: null
tags:
  - post-quantum-cryptography
  - ncsc
  - nsa
  - encryption
  - tls
  - lattice-cryptography
  - news
why_read: >-
  The original sets out who said what across the NSA, NCSC and industry, and clarifies that the
  migration timetable has not changed.
rank: 4
interest_score: 7
depth_score: 5
novelty_score: 9
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Ollie Whitehouse, CTO at the UK's NCSC, told reporters that a new and valid discovery affecting cryptography in current use exists. He declined to say which algorithms are affected. He said there is no immediate threat. The NCSC's January 2031 post-quantum migration deadline stays, though it remains under review.

This follows an NSA advisory saying frontier AI labs had disclosed nonpublic issues affecting some cryptographic systems, and urging an immediate move to post-quantum cryptography. Cloudflare's CEO added alarmed comments. A later statement co-signed by the NSA and the Office of the National Cyber Director said recent AI advances posed no immediate, widespread threat.

For engineers, the practical advice is unchanged. Carry on with PQC migration to the existing timetable. The NCSC suggests interim steps such as configuring TLS for PQC and understanding cloud providers' plans. Whitehouse put UK internet traffic at about 70 percent post-quantum protected, with internal networks in large organisations needing the most work.

The detail is thin. Anthropic published four papers on lattice cryptography, which underpins ML-KEM and ML-DSA, but none described a practical attack on any PQC algorithm. The link between those papers and the undisclosed discovery is not established in the source.
