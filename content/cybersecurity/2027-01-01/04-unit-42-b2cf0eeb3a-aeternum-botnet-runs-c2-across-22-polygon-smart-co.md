---
id: b2cf0eeb3a
title: Aeternum botnet runs C2 across 22 Polygon smart contracts
original_title: "Smart Contracts, Smarter Malware: Unmasking On-Chain Command-and-Control Campaigns"
url: https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/
source: Unit 42
kind: research
section: threat-research
date: "2027-01-01"
published_at: "2026-12-31T15:00:31.000Z"
authors:
  - Sai Sathvik Ruppa
  - Chris Navarrete
comments: null
tags:
  - etherhiding
  - aeternum
  - blockchain-c2
  - botnet
  - polygon
  - threat-hunting
  - research
why_read: >-
  You get the full threat hunting workflow for blockchain C2, including Aeternum's contract
  addresses, function selectors and the JSON-RPC traffic patterns to detect.
rank: 4
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Unit 42 reports that threat actors are moving command-and-control operations onto public blockchains using smart contracts, a technique known as EtherHiding, across Polygon, BNB Smart Chain and Ethereum. The Aeternum botnet, a C++ loader first documented in August 2026, queries the getDomain() function via selector 0xb68d1809 and spreads instructions over 22 distinct smart contract addresses on Polygon.

This removes the usual disruption options. Smart contracts run across thousands of validator nodes, so there is no server or domain to seize, and deployed code cannot be altered or removed by hosts or law enforcement. Infected hosts read C2 data through public RPC endpoints using JSON-RPC calls such as eth_call, which cost no gas and leave no transaction trace.

The traffic also blends with legitimate Web3 activity, so network-level blocking risks false positives for decentralised applications. The architecture does carry one weakness. Publishing a new C2 address or changing payload parameters requires a signed, gas-funded transaction that updates contract state and leaves a permanent, timestamped record tied to a wallet address.

Unit 42 argues that monitoring these state-changing writes turns the immutable ledger into a real-time threat intelligence source. The report walks through the threat hunting process for tracking, decompiling and mapping blockchain-based C2 infrastructure at scale.
