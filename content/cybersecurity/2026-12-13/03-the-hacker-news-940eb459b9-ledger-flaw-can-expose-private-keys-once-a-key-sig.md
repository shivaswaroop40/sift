---
id: 940eb459b9
title: Ledger flaw can expose private keys once a key signs enough transactions
original_title: Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps
url: https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-13"
published_at: "2026-12-12T11:48:35.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - ledger
  - hardware-wallet
  - private-keys
  - taproot
  - bitcoin
  - news
why_read: >-
  The original gives the affected app versions, the available updates, and Ledger's instruction to
  move funds after installing them.
rank: 3
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Ledger has disclosed a flaw in its hardware wallet devices that can let an attacker derive a private key once that key has signed enough transactions. The company said the flaw affects Taproot accounts that sent bitcoin using a Ledger Bitcoin app older than version 2.6.0, along with seven other apps that run on the devices. Updates are available, and Ledger advises users at risk to install them and then move their funds.

This matters because it breaks the core assumption behind a hardware wallet. Enough signatures from one key can expose the key itself, so every fund that key controls is at risk, not just past transactions. Updating the app fixes future signing, but a key that has already signed enough transactions may already be recoverable by an attacker. That is why Ledger tells affected users to install the updates and then move their funds.

The published disclosure does not name the seven other affected apps or state how many signed transactions an attacker needs to derive a key. Anyone running other Ledger apps should check the full advisory before assuming they are unaffected, since exposure depends on both the app version and how much a given key has signed.
