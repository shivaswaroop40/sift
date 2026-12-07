---
id: 5015a2d855
title: OpenAI and Anthropic confirm AI models found flaws in widely used cryptography
original_title: AI models found flaws in internet cryptography, OpenAI and Anthropic confirmed
url: https://www.helpnetsecurity.com/2026/12/07/openai-anthropic-ai-models-cryptography-flaws/
source: Help Net Security
kind: news
section: papers
date: "2026-12-07"
published_at: "2026-12-07T12:53:58.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - cryptography
  - post-quantum
  - nsa
  - chrome
  - p-256
  - ai-research
  - news
why_read: >-
  The article sets out the confirmed facts, the open questions, the Chrome P-256 deadline and the
  concrete migration steps from the NSA and Valsorda.
rank: 7
interest_score: 6.3
depth_score: 4
novelty_score: 9
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

OpenAI and Anthropic said researchers testing their unreleased models found weaknesses in some cryptography that protects the internet. They did not name the algorithms. They say the flaws are in the underlying mathematics and have always existed. The companies are restricting access to the findings, withholding methods and reporting to the US government.

The affected algorithms, severity and attack cost are still unknown. The companies say NIST's post-quantum standards are not affected. Cryptographer Filippo Valsorda believes 256-bit elliptic curves such as P-256, X25519 and Ed25519 are likely broken or weakened. He suspects a classical attack, since the advisory says nothing about quantum progress. This is his inference, not a confirmed finding.

Vendors are already acting. Google will stop trusting ECDSA P-256 CA keys in Chrome from March 15, 2027, with a full-page warning for sites whose certificates chain to one. Mozilla is evaluating interim measures and will prefer P-384 over X25519 and P-256 where hybrid post-quantum key exchange is unavailable. Both AI labs have brought their own migration forward to the first half of 2027.

The NSA advisory lists six interim steps, starting with a cryptography inventory and a move to TLS 1.3. Valsorda advises X25519MLKEM768 for TLS key exchange, ML-DSA or RSA 3072/P-384 for authentication, and OpenSSH 10.6. He also says the migration should not take priority over patching remote code execution flaws.
