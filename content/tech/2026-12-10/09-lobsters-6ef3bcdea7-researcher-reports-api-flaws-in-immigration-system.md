---
id: 6ef3bcdea7
title: Researcher reports API flaws in immigration systems across six countries, led by Nigeria
original_title: "God Mode at the Border: Compromising Global Passport, Visa, and Immigration Systems"
url: https://eaton-works.com/2026/12/10/god-mode-at-the-border/
source: Lobsters
kind: community
section: security
date: "2026-12-10"
published_at: "2026-12-10T19:51:39.000Z"
authors:
  - eaton-works.com via unlobito
  - eaton-works.com via unlobito
comments: https://lobste.rs/s/bxl8wi/god_mode_at_border_compromising_global
tags:
  - vulnerability-disclosure
  - api-security
  - authorization
  - keycloak
  - government-systems
  - immigration
  - community
why_read: >-
  You get a first-hand account of how weak authorisation and exposed admin portals were found across
  government systems, plus the disclosure process, though the excerpt stops before the full
  technique.
rank: 9
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

A researcher known as Eaton says he found API vulnerabilities in border, passport and visa systems in Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia and Ghana. He says all are now fixed. The claimed exposure includes 2.47 million Nigerian domestic passport applications, 1.3 million Ethiopian e-visa applications, and up to 1.5 million Ghanaian visa applications.

The Nigerian findings are the broadest. He describes admin access to international and domestic passport backoffices, visa and e-visa systems, and a border management system. In several cases he could approve or deny applications, or change fees. In Ethiopia he could also change visa validity. Ghana's portal used unsalted MD5 passwords. Zambia's API allowed passport lookups by name.

The start was simple. In autumn 2025 he searched Bing for "backoffice admin login" and found Nigeria's passport backoffice. He says the cause was broken object level authorisation. The visible part of the write-up has the consumer site issuing Keycloak tokens, and him patching client-side Keycloak code to get past a token error on the backoffice. The excerpt cuts off before the full method.

The claims are the author's own and come from a Black Hat Europe talk write-up. The source offers no independent confirmation, and the text is truncated before the technical detail. The post also shows exposed records of well-known people, which is a questionable choice given the stated redaction of sensitive data.
