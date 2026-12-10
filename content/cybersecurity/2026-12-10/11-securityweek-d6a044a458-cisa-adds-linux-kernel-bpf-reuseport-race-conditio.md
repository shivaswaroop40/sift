---
id: d6a044a458
title: CISA adds Linux kernel BPF reuseport race condition to KEV after LLM-assisted attack attempts
original_title: Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV
url: https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-10"
published_at: "2026-12-10T14:28:05.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - linux-kernel
  - cve-2026-52910
  - cisa-kev
  - bpf
  - use-after-free
  - llm-assisted-attacks
  - news
why_read: >-
  The piece gives the CVE, the affected mechanism, the CISA deadline and the CrowdStrike link to an
  LLM-assisted campaign, plus the other five bugs added to KEV.
rank: 11
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CISA has added CVE-2026-52910 (CVSS 7.8) to its Known Exploited Vulnerabilities catalogue. The flaw is a race condition in the Linux kernel's BPF reuseport mechanism. A classic BPF program can be detached without waiting for the RCU grace period while existing readers still access it. That causes a use-after-free and memory corruption.

A local attacker could use it to crash a system, escalate privileges or possibly run code as root. Researcher Eulgyu Kim reported it with a working exploit reproducer. It was disclosed publicly in June, and fixes are available in Linux stable kernel trees.

CISA gave no exploitation details. The NVD entry points to a 7 December CrowdStrike report on attempts in October against Ubuntu 24.04 systems. These were part of an LLM-assisted campaign against Apereo CAS deployments. CrowdStrike said the attempts likely failed.

Federal agencies must patch within three days under BOD 26-04 and carry out forensic triage to check for compromise. The directive only binds federal bodies, but CISA advises all organisations to prioritise KEV entries.
