---
id: b812d9d87c
title: Leaked Adoptium key signed altered Temurin 17 marketplace download link
original_title: Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL
url: https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-25"
published_at: "2026-12-25T06:09:38.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - supply-chain
  - code-signing
  - java
  - adoptium
  - credential-leak
  - news
why_read: >-
  The original picks up where this excerpt cuts off, covering the wider CI exposure behind the
  leaked signing key.
rank: 1
interest_score: 8
depth_score: 6
novelty_score: 9
utility_score: 9
scored: true
model: glm-5.3
---

A bot account belonging to Eclipse Adoptium changed the marketplace download link for a Linux build of Eclipse Temurin 17, the project's widely used free Java development kit, to point at an outside web host. The altered listing stayed live for just over four minutes. It carried fresh signatures that verify against the project's marketplace signing key. Researchers found the tampering hours after that key was leaked.

The attack defeats the usual check for supply-chain tampering. A pipeline that verifies signatures before installing a Java build would have accepted the altered listing as authentic, because the signatures matched the project's own key. Anyone who fetched the Linux Temurin 17 build during the four-minute window may have downloaded from an outside host. The attacker needed both the bot account, to edit the listing, and the leaked key, to sign it.

Several details are missing. The report does not say what the outside host served, whether anyone downloaded from it during the window, or how the bot account and signing key were compromised. The source text also breaks off after mentioning that key and other CI material, so the full scope of the exposure is unclear.
