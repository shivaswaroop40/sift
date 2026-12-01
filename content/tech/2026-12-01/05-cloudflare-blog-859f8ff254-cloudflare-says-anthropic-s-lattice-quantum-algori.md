---
id: 859f8ff254
title: >-
  Cloudflare says Anthropic's lattice quantum algorithms pose no practical threat to ML-KEM or
  ML-DSA
original_title: Post-quantum cryptography is still safe
url: https://blog.cloudflare.com/pq-is-still-safe/
source: Cloudflare Blog
kind: blog
section: security
date: "2026-12-01"
published_at: "2026-12-01T01:04:14.000Z"
authors:
  - JP Aumasson
comments: null
tags:
  - post-quantum
  - cryptography
  - ml-kem
  - ml-dsa
  - lattices
  - cloudflare
  - blog
why_read: >-
  You get a short, sourced account of why the new lattice results do not alter post-quantum
  migration plans, including the qubit and complexity figures behind that view.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

On 30 November Anthropic published four papers on lattice cryptography, with a Lean formalisation. The main paper describes quantum algorithms for Module-LWE and Module-SIS, the problems behind ML-KEM and ML-DSA. Cloudflare says the work is purely theoretical and does not affect deployed cryptosystems. It reports that 73% of human traffic to Cloudflare is already post-quantum encrypted.

Cloudflare gives two reasons the attack is impractical. A straightforward implementation needs at least billions of logical qubits, while current machines have thousands. The runtime is also what it calls a galactic algorithm. Against ML-DSA the paper's estimates put the cost at 2^x with x above a thousand, compared with a target security level of 2^128 for the smaller instance.

For anyone planning a post-quantum migration, the post argues that nothing here changes the plan. Quantum computers are said to be far more likely to break RSA and elliptic curves before lattices. Standards are chosen with security margins, so improved attacks may shave off a little security without breaking them.

Treat the framing with care. This is a vendor with a stake in post-quantum deployment, writing about a rival's research. It also says the work could start a wave of AI-assisted lattice research, and that the techniques are novel. Its claims on AI's wider effect on cryptanalysis are opinion, not findings.
