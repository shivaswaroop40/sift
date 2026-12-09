---
id: 53416bc266
title: LLM-assisted attacker breached three Apereo CAS servers and stole authentication secrets
original_title: AI-assisted hackers stole auth secrets in Apereo CAS attacks
url: >-
  https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/
source: BleepingComputer
kind: news
section: incidents
date: "2026-12-09"
published_at: "2026-12-08T22:26:09.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - apereo-cas
  - sso
  - spel-injection
  - ai-assisted-attacks
  - crowdstrike
  - credential-theft
  - news
why_read: >-
  Read it for the per-victim breakdown of what was stolen and the three concrete mitigations, plus
  CrowdStrike's evidence for AI-driven speed.
rank: 9
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

CrowdStrike reports that an attacker using an LLM-assisted framework compromised three organisations running Apereo CAS, the open-source single sign-on platform. The intrusions ran between 4 and 9 October against a US logistics firm, a multinational insurer and a US insurer. Each lasted up to three hours. CrowdStrike points to commands at sub-second intervals and rapid adaptation to failures as signs of AI use.

The likely entry point was an unauthenticated Spring Expression Language injection flaw that gives remote code execution. It had no CVE, so scanners and patch programmes were less likely to flag it. Apereo fixed it in CAS 7.3.8.3 on 8 September, about a month before the attacks. The vendor says AI analysis found the flaw almost entirely.

The theft was serious at the insurers. At the multinational, about 9,000 TOTP seeds, Kerberos keytabs, SAML signing keys and OAuth/JWT signing material were taken, which could allow MFA bypass and authentication forgery. At the US insurer, the attacker decrypted credentials, Kerberoasted six service accounts, extracted a LAPS password and stole a wildcard TLS private key.

Some attempts to widen access failed, and CrowdStrike did not establish whether the stolen secrets were used. Recommended steps are to upgrade to 7.3.8.3 or later, restrict outbound access from CAS instances, and watch for unusual child processes spawned by the Java CAS process.
