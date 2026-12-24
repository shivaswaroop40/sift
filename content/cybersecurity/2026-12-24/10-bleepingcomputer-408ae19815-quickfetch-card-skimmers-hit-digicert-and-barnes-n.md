---
id: 408ae19815
title: QuickFetch card skimmers hit DigiCert and Barnes & Noble via hijacked scripts
original_title: DigiCert, Barnes & Noble sites compromised to steal credit cards
url: >-
  https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-24"
published_at: "2026-12-23T17:40:49.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - web-skimming
  - supply-chain
  - third-party-scripts
  - digicert
  - quickfetch
  - news
why_read: >-
  You get Sansec's full timeline, the OneLink and Clarip compromise chains, and indicators of
  compromise for detecting QuickFetch's servers and domains.
rank: 10
interest_score: 5.3
depth_score: 5
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Sansec found a payment card skimmer on DigiCert's shopping cart on December 22, injected through TransPerfect's OneLink translation service. The skimmer captured card numbers, expiry dates, CVVs, names, addresses, phone numbers and email addresses, encrypting each record with an RSA public key and exfiltrating it over WebRTC. A day earlier, the same actor compromised two scripts hosted by privacy software provider Clarip, affecting Barnes & Noble, SparkNotes, Paper Source, Music & Arts and Musician's Friend. Both scripts were cleaned the same day.

The actor, tracked as QuickFetch, has been active since at least June. Sansec's historical data shows it began by compromising 72 small online stores, moved to supply chain attacks in October, and turned to major brands in December. Sansec linked the activity through a recurring RSA key, shared command-and-control infrastructure, and batches of domains registered seconds apart. Past targets include Gap, Lowe's, Spectrum, Fandango, PacSun and The Children's Place.

Sansec suspects QuickFetch compromises legitimate JavaScript files hosted on Amazon S3, Azure and Google Cloud, using stolen credentials or misconfigurations. Visitors to DigiCert's cart loaded a modified OneLink configuration that pulled the poisoned script onto the site. Sansec found no malicious code in configurations of 77 other OneLink customers, suggesting DigiCert was targeted specifically. Only Fandango has confirmed theft to customers; skimmer presence at the other brands is unverified.

Sansec also found preparations for attacks on StubHub, Samsonite, American Tourister, Brooks Running and Jersey Mike's, though no skimmer has been confirmed on those sites. It has published indicators of compromise covering the servers and domains used in QuickFetch attacks.
