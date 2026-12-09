---
id: 4c3388720b
title: Researchers detail a one-shot RCE chain in IIS and ASP.NET Framework
original_title: "NemesIIS: The Path to RCE in Microsoft IIS"
url: https://www.slcyber.io/research/nemesiis-writeup
source: Lobsters
kind: community
section: security
date: "2026-12-09"
published_at: "2026-12-09T08:15:30.000Z"
authors:
  - slcyber.io via buherator
  - slcyber.io via buherator
comments: https://lobste.rs/s/dqqbh4/nemesiis_path_rce_microsoft_iis
tags:
  - iis
  - aspnet
  - rce
  - vulnerability-research
  - windows
  - path-traversal
  - community
why_read: >-
  Read it for the full exploit chain mechanics if you run IIS with ASP.NET Framework, since
  in-the-wild exploitation is already confirmed.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5
---

A security researcher publishes full technical details of a remote code execution chain affecting stock Windows IIS servers running ASP.NET Framework. The exploit uses a single crafted HTTP request combining path traversal tricks, legacy path handling quirks, and shortname/NTFS stream parsing oddities (::$INDEX_ALLOCATION) to achieve code execution. Disclosure was delayed to give defenders time to patch, but publication followed after a PoC appeared via VulnCheck and GreyNoise recorded in-the-wild exploitation.

The bug class sits in the confusing overlap between IIS's native path parsing and ASP.NET's own view of request paths (FilePath, Path, PhysicalPath), a long-standing source of authorization bypass bugs in IIS. It only affects ASP.NET Framework apps, not ASP.NET Core or Kestrel, but that includes widely deployed software like Exchange and SharePoint, making this relevant to anyone still running legacy .NET Framework web stacks.

The researcher also notes using AI models (GPT 5.6-Sol, then Daybreak Blue 6 Astra) to accelerate reverse engineering of IIS's native code, cutting what was previously a slow manual process. This is presented as context for how the bug was found rather than a core technical claim, so treat it as anecdotal rather than a validated methodology.
