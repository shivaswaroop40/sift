---
id: 7c5aa781ff
title: Researchers build four working bribery attacks on EU wallet credentials
original_title: Digital identity bribery is possible with EU wallet credentials, researchers show
url: https://www.helpnetsecurity.com/2026/12/14/digital-identity-bribery-eu-wallet-credentials/
source: Help Net Security
kind: news
section: papers
date: "2026-12-14"
published_at: "2026-12-14T06:30:18.000Z"
authors:
  - Mirko Zorz
comments: null
tags:
  - identity-wallet
  - smart-contracts
  - credentials
  - bribery
  - eu
  - news
why_read: >-
  You get the full detail of all four attacks, the gas costs, and the issuer-side fixes where device
  binding and unlinkability fall short.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

Researchers built four working attacks showing that signed credentials from systems like the EU Digital Identity Wallet can serve as proof for automated bribes. Each pairs a signed record with a smart contract or a trusted execution environment that holds the money, checks the evidence, and pays out without either party trusting the other. The evidence is what the system hands out anyway. A government signature that convinces a website can be checked just as easily by a stranger's contract.

The exposure covers wallet holders and the services that collect their data. EU member states must make the wallets available to citizens and residents, and several US states already issue mobile driver's licences with signed attributes. Device binding blocks replayed presentations, but a contract only needs the issuer's signature, and binding does not stop the phone's owner cooperating with a briber. For services that accept wallet credentials, a signed presentation sitting in logs is the thing a briber would pay for.

One contract pays the first service that submits a government-signed credential revealing a target's address. Another pays per receipt for Austria's citizens' initiatives, which reach the National Council at 100,000 signatures; organisers received €17,107.50 against €3,421.50 in fees, and the payout works out to about 14 cents per signature after fees, using about 12.77 million gas units per claim. A third escrows payment in secure hardware for a doctor writing a requested e-prescription; TLSNotary proves it reached the national database, and the deposit is burned if no proof arrives.

The authors concede that a generic technical fix appears out of reach. Issuers should hand out publicly verifiable records only where a service requires them, and unlinkability should be paired with rate limits on tokens per user. For personal data, designated-verifier credentials leave only the intended service able to check a presentation, and since it could forge one itself, its proof is worthless to a briber. Austria's Interior Ministry could drop the signature on support receipts, leaving the initiative contract nothing to pay against.
