---
id: de3449654b
title: Card skimmers hit Lowe's, Spectrum, Vevor and dozens more e-commerce sites
original_title: A new era of meaner, stealthier payment card skimming attacks is dawning
url: >-
  https://arstechnica.com/security/2026/12/credit-card-skimmer-attacks-on-e-commerce-sites-are-back-in-a-big-way/
source: Ars Technica
kind: news
section: security
date: "2026-12-19"
published_at: "2026-12-18T17:23:52.000Z"
authors:
  - Dan Goodin
comments: >-
  https://arstechnica.com/security/2026/12/credit-card-skimmer-attacks-on-e-commerce-sites-are-back-in-a-big-way/#comments
tags:
  - skimming
  - web-security
  - webrtc
  - supply-chain
  - e-commerce
  - news
why_read: >-
  The original spells out the WebRTC exfiltration channel, the Cloudflare TURN relay abuse and how
  each infected site was compromised.
rank: 9
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

InfoHawk reported on Thursday that payment card skimmers were running on lowes.com, spectrum.com and vevor.com, sites that drew 77 million visitors between them in November. The firm has detected similar infections at 64 sites since September. Lowe's and Vevor were compromised directly. Spectrum's infection came through an outside supplier. Report-URI independently confirmed the Lowe's skimmer by completing a transaction with a test card.

The technique matters to anyone who builds or monitors checkout flows. The skimmers vary their behaviour by visitor, location, time and consent choices, and most send card data over WebRTC data channels rather than HTTP, routed through Cloudflare's TURN relay. Tools that watch a page's web requests will not see the theft. Cloudflare removed the accounts behind the November wave, but new ones appear to be in use.

Other reports show the same supply-chain pattern. Guardio Labs found skimmer code on the checkout pages of 80 US newspaper sites after attackers added a single line to a subscription form shared by sites using the Payway processor. Reflectiz found eight more infected sites, plus a modified UserWay accessibility widget that loaded a skimmer from the vendor's own AWS instance.

InfoHawk suspects AI is changing the economics of these attacks by running at scale the search for weak points far down the vendor chain. It has no direct evidence AI was used here. The variety of routes observed is what fits the hypothesis. Vevor's skimmer was the outlier, using the Payhijack kit to send encrypted data over ordinary web requests.
