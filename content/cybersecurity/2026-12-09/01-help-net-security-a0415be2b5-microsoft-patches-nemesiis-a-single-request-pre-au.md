---
id: a0415be2b5
title: Microsoft patches NemesIIS, a single-request pre-auth RCE in IIS and classic ASP.NET
original_title: Microsoft fixes NemesIIS, a one-request RCE hitting IIS, SharePoint and Exchange (CVE-2026-142748)
url: https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/
source: Help Net Security
kind: news
section: vulnerabilities
date: "2026-12-09"
published_at: "2026-12-09T11:55:49.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - patch-tuesday
  - nemesiis
  - iis
  - asp-net
  - exchange
  - sharepoint
  - news
why_read: >-
  The article gives the patch and mitigation steps for NemesIIS and the two exploited Microsoft
  bugs, plus Beaumont's view on prioritisation and detection.
rank: 1
interest_score: 8.7
depth_score: 7
novelty_score: 9
utility_score: 10
scored: true
model: claude-sonnet-5-5
---

Microsoft's December 2026 Patch Tuesday covered over 1,300 vulnerabilities, including CVE-2026-142748, nicknamed NemesIIS. It is a pre-authentication RCE in IIS and classic ASP.NET on .NET Framework. An attacker sends one crafted request to an application that allows runtime compilation and runs code with the web application's permissions.

Searchlight Cyber researcher Adam Kues found it, with help from OpenAI's Daybreak models. He says it is a logic flaw, not memory corruption, and needs no specific application, non-default configuration or prior access. All current IIS with ASP.NET Framework, from Windows Server 2012 to 2025, is affected.

VulnCheck lists SharePoint and Exchange as targets, since they use the same runtime compilation pipeline. watchTowr has already seen exploitation attempts. Kevin Beaumont expects fast, reliable exploitation and advises patching internet-facing hosts, or applying WAF mitigations, within a day or two. Microsoft says the .NET Framework update is the only full fix.

Two other bugs were already exploited. CVE-2026-145693 is an Exchange zero-day with no fix yet, so apply Microsoft's Exchange mitigation. CVE-2026-139934 in Azure API Management Classic tiers is fixed server-side, but some customers may need to rotate secrets in APIM and Key Vault. ZDI also flagged 17 wormable-class bugs.
