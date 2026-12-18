---
id: 09c83a7e9b
title: Kiltz improves ECC attack a day after Zhang, but hidden constants keep it impractical
original_title: New Cryptanalytic Results Against ECC
url: https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html
source: Schneier on Security
kind: blog
section: papers
date: "2026-12-18"
published_at: "2026-12-17T12:06:30.000Z"
authors:
  - Bruce Schneier
comments: null
tags:
  - ecc
  - cryptanalysis
  - p-256
  - secp256k1
  - pollard-rho
  - blog
why_read: You get Ptacek's assessment of the new ECC attack bounds and why they do not yet threaten P-256.
rank: 10
interest_score: 7
depth_score: 6
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

Eike Kiltz has published a cryptanalytic result against elliptic curve cryptography that improves on one Kaiya Zhang posted a day earlier. According to Thomas Ptacek, Zhang's attack carried a constant factor of the square root of 12, which put its crossover point with Pollard's rho past mainstream curve strength. At a constant of 2, he writes, P-256 and secp256k1 would be dead. But the bounds currently hide a huge constant factor that takes the attack off the table as stated.

P-256 and secp256k1 are mainstream curves, so an attack that beats Pollard's rho at their strength would break them. Nothing here demands action today. The significance is the pace. Ptacek calls the change in this line of attacks drastic, delivered within 12 to 24 hours, and further improvements could move the crossover point into range of deployed curves.

The result is not yet confirmed. Ptacek opens his comment with 'if this holds', so treat the improved bound as provisional. Schneier adds in an edit that Zhang used GPT 6.3 Astra on the work. He also notes that both Zhang and Kiltz are academic cryptographers and mathematicians.
