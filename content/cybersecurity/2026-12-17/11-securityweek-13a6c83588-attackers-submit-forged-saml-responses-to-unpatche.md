---
id: 13a6c83588
title: Attackers submit forged SAML responses to unpatched SAP NetWeaver
original_title: Max-Severity SAP NetWeaver Vulnerability Exploited in Attacks
url: https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-17"
published_at: "2026-12-16T11:18:31.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - sap-netweaver
  - saml
  - authentication-bypass
  - cve-2026-120017
  - detection
  - news
why_read: >-
  You get Onapsis's account of the SAML trust break, the observed attack sequence, and the log
  checks to find exploitation on your NetWeaver systems.
rank: 11
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Onapsis has observed automated attacks against CVE-2026-120017, a maximum-severity flaw in SAP NetWeaver patched in November 2026. The bug sits in SAP's SAML 2.0 single sign-on implementation. NetWeaver AS ABAP, acting as a service provider, fails to verify the signatures on incoming assertions, so an attacker can forge authentication responses and impersonate any ABAP user, including privileged ones.

The attack needs no credentials and no account at the organisation's identity provider. The attacker only needs network access to the Assertion Consumer Service or to an ICF service with SAML enabled, plus the name of an existing user. Many such systems are reachable from the internet because Fiori apps and web front ends are often exposed to employees, partners and suppliers. The flaw could allow full system compromise.

The in-the-wild activity began a month after patches arrived. Attackers queried SAML metadata, requested the Fiori launchpad, and submitted forged unsigned SAML responses naming privileged standard accounts such as SAP* and DDIC, all in quick succession. The requests used purpose-built user agents, suggesting tools tailored to this flaw. Onapsis did not confirm successful logons and has seen no public proof-of-concept code.

For detection, look for metadata downloads followed by SAML requests, SAML requests without an identity provider round trip, bursts of SAML POST requests, and logons from unexpected administrators or networks. On unpatched internet-facing systems, check for unknown user accounts, changes to roles and authorisations, and unexpected calls made with the impersonated account. SAP also advises that, where SAML 2.0 SSO is not used, SAML endpoints should not be exposed to the internet.
