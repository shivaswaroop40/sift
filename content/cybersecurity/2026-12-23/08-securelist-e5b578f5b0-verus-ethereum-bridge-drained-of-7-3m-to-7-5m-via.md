---
id: e5b578f5b0
title: Verus-Ethereum bridge drained of $7.3m to $7.5m via mismatched parsing of notarizations
original_title: "The signed checkpoint that told two different stories: the Verus-Ethereum incident"
url: https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/
source: Securelist
kind: research
section: incidents
date: "2026-12-23"
published_at: "2026-12-23T10:00:34.000Z"
authors:
  - Elsayed Elrefaei
  - Kaspersky Security Services
comments: https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/#respond
tags:
  - cross-chain
  - bridge
  - ethereum
  - notarization
  - smart-contracts
  - dfir
  - research
why_read: >-
  A full reconstruction of the attack timeline, the parsing bug behind it, detection ideas that fire
  before payout, and indicators of compromise.
rank: 8
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

On 23 July 2026 the Verus-Ethereum bridge lost between $7.32 million and $7.54 million. No signature was forged and no validator key was stolen. The attacker exploited a difference in how the two chains parsed the same signed notarization. Verus inserts proof roots into a map keyed by system ID, where a duplicate entry does not overwrite the first. Ethereum's Solidity parser updates the state root on every matching entry, so a later duplicate wins. The same signed bytes yielded two different trusted roots.

Eleven legitimate notary daemons signed the notarization, which carried a genuine root and a later malicious root for the same system ID. At 01:48 UTC the attacker ran a genuine 0.01 VRSC export to seed reusable transaction structure. Two Ethereum transactions calling setLatestData(), at 03:23:35 and 03:41:47 UTC, installed the malicious root. At 03:45:59 UTC a fabricated import with altered hashtransfers, numInputs and firstinput fields released funds from reserves. A second weakness let the payout exceed the value actually exported from Verus.

For anyone building or defending bridges, the lesson is that a valid multi-party signature does not guarantee that two implementations read the signed fields the same way. Duplicate-key handling in parsers is an attack surface in its own right. The article lists four detections that fire before funds leave the bridge, including duplicate proof root IDs, divergent decoder results, chain state mismatch, and value discrepancy between the proof and the exported amount. It also gives DFIR steps and indicators of compromise.
