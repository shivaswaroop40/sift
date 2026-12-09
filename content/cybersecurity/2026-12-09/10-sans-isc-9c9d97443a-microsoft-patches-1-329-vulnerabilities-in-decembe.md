---
id: 9c9d97443a
title: Microsoft patches 1,329 vulnerabilities in December, two already exploited
original_title: "Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)"
url: https://isc.sans.edu/diary/rss/33588
source: SANS ISC
kind: blog
section: vulnerabilities
date: "2026-12-09"
published_at: "2026-12-08T22:19:54.000Z"
authors: []
comments: null
tags:
  - patch-tuesday
  - microsoft
  - exchange
  - iis
  - azure
  - exploited-vulnerabilities
  - blog
why_read: >-
  The original has the full CVE table with severity and CVSS scores, plus the iis2bleed link for
  deciding what to patch first.
rank: 10
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Microsoft's December Patch Tuesday covers 1,329 vulnerabilities. Two are being exploited, two others were already public, and 107 are rated critical. SANS ISC notes this continues a run of releases above 1,000 fixes.

The exploited flaws include CVE-2026-139934, an Azure API Management elevation of privilege bug rated 9.8. It was fixed in November, but customers must still rotate affected keys. A spoofing flaw in Exchange Server is also exploited. Several critical Exchange remote code execution bugs are patched alongside it.

SANS suggests patching CVE-2026-145705 first. Called "iis2bleed", it appears trivially exploitable to read secrets such as web.config from IIS. CVE-2026-145693 is an Outlook Web Access XSS flaw that needs user interaction. Microsoft published a workaround for it before the release.

Hyper-V gets around 30 fixes, many critical, and Office has a large batch. The SANS advice is not to triage each item individually and to spend the time deploying patches. The source text is truncated, so the table is incomplete.
