---
id: 10548ec452
title: Oracle patches 24-year-old database flaw allowing unauthenticated code execution
original_title: Oracle squashes critical database bug that's been lurking since 2002
url: >-
  https://www.theregister.com/security/2026/12/17/oracle-squashes-critical-database-bug-thats-been-lurking-since-2002/5317373
source: The Register
kind: news
section: security
date: "2026-12-18"
published_at: "2026-12-17T17:35:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - oracle
  - database
  - security
  - rce
  - patching
  - news
why_read: >-
  The original details the vulnerable XML DB code path, the affected release ranges, and NHS
  England's 72-hour patching guidance.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Oracle has patched a critical vulnerability that has existed in its database code since 2002. The flaw, CVE-2026-127507, is dubbed Oracle24Shell and carries a CVSS score of 9.8. Researchers at Xint traced it to Oracle Database 9.2.0.1 and found it still present in Oracle Database Free 23.26.3. The bug sits in XML DB, where an error in authentication processing corrupts memory before credentials are checked, enabling remote code execution with no username or password.

Xint demonstrated command execution as the oracle operating-system account against a default installation of Oracle Database Free 23.26.3 on x86-64 Linux. The exploit needed network access to the database listener and knowledge of the XDB service name, but no valid credentials. Oracle fixed the bug in its December Critical Security Patch Update, released on Tuesday, which carried 305 patches across its portfolio. Supported affected releases span 19.3 to 19.32, 21.3 to 21.24, and 23.4.0 to 23.26.3.

Fixes are in 19.33 and 23.26.4, with a December patch for 21.x. Oracle does not test unsupported releases, so sites on retired versions must upgrade. NHS England rates future exploitation as likely and wants patches applied within 72 hours. Where patching is delayed, limiting network access to the affected services is the fallback, though Oracle warns this can break some applications.

Xint attributes the bug's longevity to its location in a neglected component, since most Oracle Database security research targeted core functions. The firm, which uses AI for vulnerability discovery, expects attacks on overlooked auxiliary features to rise over the next three to six months as open-weight models improve.
