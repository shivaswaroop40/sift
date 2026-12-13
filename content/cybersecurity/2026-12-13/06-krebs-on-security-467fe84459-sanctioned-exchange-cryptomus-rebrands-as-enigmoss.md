---
id: 467fe84459
title: Sanctioned exchange Cryptomus rebrands as Enigmoss with botnet-style domain failover
original_title: Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model
url: https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/
source: Krebs on Security
kind: news
section: threat-research
date: "2026-12-13"
published_at: "2026-12-11T13:07:34.000Z"
authors:
  - BrianKrebs
comments: >-
  https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/#comments
tags:
  - cryptomus
  - enigmoss
  - sanctions-evasion
  - crypto-exchange
  - money-laundering
  - news
why_read: >-
  The original details the domain registrations, SDK fallback code and certificate transparency logs
  tracing Cryptomus's shift to Enigmoss.
rank: 6
interest_score: 6.3
depth_score: 7
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Cryptomus, the cryptocurrency exchange sanctioned by the United Kingdom on October 8 for processing payments that benefit Russian banks, is rebranding again. Krebs on Security reports the platform, previously Xeltox Enterprises and Certa Payments, is moving to the name Enigmoss, its fifth identity since 2022. In the days around the sanctions it registered several dozen new payment domains, including enigmoss.com, rootpeek.com and cryptomire.com, most pointing to a single server in Poland.

The rebrand comes with a resilience mechanism. New Enigmoss SDKs published across GitHub, Packagist, npm and PyPI include a fallback domain, tavrion.org. If a payment API or domain is seized or blocked, merchant servers automatically query tavrion.org within seconds, pull a signed replacement payment API domain, and swap the customer-facing checkout brand. Domain seizures and registrar suspensions therefore no longer cut off the payment flow.

The scale matters for anyone tracking illicit flows. TRM Labs found Cryptomus processed more than $7 billion in transactions since 2022, and Canada fined it a record CAD $176 million for anti-money laundering failures, including thousands of unreported transactions linked to ransomware, sanctions evasion and darknet markets. Merchants that relied on Heleket, such as the disposable SMS service MistSMS, already reference Enigmoss for payments.

Heleket halted withdrawals on November 9, citing a technical issue amid press reports of unauthorized attempted withdrawals, and Namecheap suspended heleket.com four days later. A UK firm called Tavrion Ltd, incorporated 12 days after the Canadian fine, shares a name with the fallback domain, though any connection remains unclear.
