---
id: 1add4ed884
title: Phishing kit for 40 US and UK banks serves pages only when an operator approves
original_title: Cloaked phishing kit built for live vishing calls targets customers of some 40 banks
url: https://www.helpnetsecurity.com/2026/12/18/vishing-phishing-kit-us-uk-banks/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-18"
published_at: "2026-12-18T10:12:36.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - vishing
  - phishing-kit
  - banking-fraud
  - social-engineering
  - threat-intel
  - news
why_read: >-
  You get urlscan's full breakdown of the operator panel, the decoy rotation and the Jugged calling
  and SMS tools sold with the kit.
rank: 8
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

urlscan's Threat Research Team has found a phishing kit impersonating around 40 US and UK banks, including Chase, Wells Fargo, Bank of America, Barclays and Santander. It is built for live vishing calls, with a caller walking the victim through each step. The kit collects username and password, phone number with a six-digit OTP, then Social Security Number, card details and ATM PIN, and an operator approves each batch before the next loads.

The kit filters crawlers with a proof-of-work challenge before any content loads. When no operator is online it serves decoys, such as a CS:GO fan page or a domain-parked notice. One hostname served the live kit at 08:18 UTC on 2 December and a parked page 45 minutes later. A single clean scan of a hostname in this cluster cannot confirm it is safe.

The same servers host the supporting tools. A Telegram Mini App dialer bills $0.35 per minute and stores a caller ID on the account. A rebranded JuggedSMS copy carries 96 ready-made texts, eight for each of 12 US financial institutions, many asking for a YES or NO reply that flags a recipient for a follow-up call. A Telegram bot sells $350 keys for automated Press 1 robocall campaigns.

The kit can route stolen data to separate operator panels depending on the URL path, which suggests different callers or affiliates share one phishing domain. urlscan assesses at moderate confidence that the phishing operator and the Jugged seller are the same actor or closely connected, though customers may be the ones making the calls.
