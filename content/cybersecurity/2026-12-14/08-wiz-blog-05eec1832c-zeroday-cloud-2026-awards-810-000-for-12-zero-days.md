---
id: 05eec1832c
title: ZeroDay.Cloud 2026 awards $810,000 for 12 zero-days in core cloud software
original_title: "ZeroDay.Cloud 2026 Results: $810,000 Awarded Across 12 Confirmed Zero-Days"
url: https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results
source: Wiz Blog
kind: research
section: vulnerabilities
date: "2026-12-14"
published_at: "2026-12-14T18:17:37.000Z"
authors:
  - Nir Ohfeld
  - Nir Ohfeld
comments: null
tags:
  - zero-days
  - gvisor
  - postgresql
  - container-escape
  - vulnerability-research
  - bug-bounty
  - research
why_read: >-
  The full results table lists every payout, target and researcher, plus details of the Sprint
  findings and Wiz's case for an assume-vuln defensive posture.
rank: 8
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Wiz Research's ZeroDay.Cloud 2026 competition, run at Black Hat Europe with AWS, Google Cloud and Microsoft, produced 12 confirmed zero-days in foundational cloud software across two days and 24 live hacking sessions, earning $810,000 in bounties. Idan Avishai won the champion title and $300,000 after demonstrating an arbitrary-image container escape in gVisor and a pre-authentication remote code execution flaw in PostgreSQL. Ikotas Labs separately demonstrated the gVisor escape for the same $200,000 bounty.

The targets were the building blocks of most production environments, including containerd, Docker, Envoy, Fluent Bit, the Linux kernel, LiteLLM, the NVIDIA Container Toolkit, PostgreSQL and Redis. A pre-authentication RCE in PostgreSQL and escapes from gVisor, a sandbox built for untrusted multi-tenant workloads, show that even purpose-built isolation boundaries hold exploitable flaws. Wiz calls the defensive lesson assume vuln, meaning fully patched software can still contain vulnerabilities an attacker could find.

The parallel ZeroDay.Sprint CTF asked attendees to find real, unseeded flaws across 13 open-source technologies including PostgreSQL, MariaDB, Redis, SQLite, FFmpeg, ImageMagick, Ghostscript and libarchive. In under 30 hours participants uncovered 37 distinct vulnerabilities across 12 projects, and Wiz's post-event review identified 17 zero-days among them. Flags were captured in 11 of 12 challenges. Wiz credits the pace partly to AI making it practical to analyse unfamiliar codebases and build working exploits.
