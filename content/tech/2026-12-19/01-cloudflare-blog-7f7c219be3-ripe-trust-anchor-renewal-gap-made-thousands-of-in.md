---
id: 7f7c219be3
title: RIPE trust anchor renewal gap made thousands of invalid BGP routes visible
original_title: Observing BGP during an RPKI outage
url: https://blog.cloudflare.com/bgp-during-rpki-outage/
source: Cloudflare Blog
kind: blog
section: infrastructure
date: "2026-12-19"
published_at: "2026-12-18T16:45:08.000Z"
authors:
  - Bryton Herdes
comments: null
tags:
  - rpki
  - bgp
  - routinator
  - ripe-ncc
  - routing-security
  - blog
why_read: >-
  The original traces the certificate timeline, the relying party fetch logs, and the BGP evidence
  for how far invalid routes spread.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

On November 18, 2026 the renewed RIPE NCC RPKI trust anchor certificate entered publication at 14:10:02 UTC but was not valid until 14:25:43 UTC. Relying parties could fetch a not-yet-valid certificate for up to 15 minutes. The trust anchor is the only RPKI object with no defined fallback when validation fails, so a bad one removes every object beneath it from the validation result.

Routinator, the validator with the largest market share, had not yet implemented RFC 10097, the tiebreaking rules published on the day of the incident that handle not-yet-valid certificates. Its validation broke for many networks. RIPE RIS route collector data shows thousands of previously Invalid prefixes becoming visible. Many had the correct origin AS but an incorrect maxLength, and some look like traffic engineering between networks.

The blast radius depended on validator choice. rpki-client, the second most widely implemented, had been patched since version 9.1 in June 2024. Routes marked Invalid moved to NotFound for affected networks, so origin validation no longer rejected them. The incident shows RPKI now underpins routing stability as well as security, and the accompanying RIPE Labs analysis points to protocol changes and diverse validator implementations as mitigations.
