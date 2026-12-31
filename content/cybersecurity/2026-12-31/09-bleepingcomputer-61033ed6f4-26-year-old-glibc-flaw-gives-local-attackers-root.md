---
id: 61033ed6f4
title: 26-year-old glibc flaw gives local attackers root on default Linux installs
original_title: 26-year-old Linux glibc flaw gives hackers root on most distros
url: >-
  https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-31"
published_at: "2026-12-30T12:51:52.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - glibc
  - privilege-escalation
  - linux
  - setuid
  - utf-7
  - news
why_read: >-
  The writeup explains the UTF-7 translation mechanism, lists affected and unaffected distributions,
  and gives patch details for CVE-2026-136270.
rank: 9
interest_score: 6.7
depth_score: 5
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A 26-year-old local privilege escalation flaw in the GNU C Library, tracked as CVE-2026-136270 and dubbed glib*hit, lets unprivileged local users gain root on default installations of major Linux distributions. Wakefield researchers found it using AI agents and demonstrated root on Debian 11 to 13, Ubuntu Desktop 20.04 to 26.04, RHEL 8 and 9, Fedora 45 Workstation, Amazon Linux 2023, openSUSE Leap 15.6 and Arch Linux. glibc shipped a patch on December 8.

The bug sits in the OUTPUT_CHARSET environment variable, which is not sanitized and is passed to setuid programs such as su, sudo, passwd and umount. An attacker who forces error messages into UTF-7 makes the translator turn the string terminator into ordinary letters. The program then reads past the end of the message into neighbouring memory containing commands the attacker planted, gaining administrator access without a password.

Exploitation is quick. On Ubuntu each attempt takes tens of milliseconds, so a 1 in 250 success rate still means root within seconds. RHEL 9 on a real VM takes about half an hour on average. On RHEL and its rebuilds, glibc's own translations are not needed, since su and umount ship their own inside the signed util-linux package.

Alpine Linux, which uses musl, is not affected. Minimal Ubuntu server and cloud images without language packs, and most standard container images that omit localization files, are also unaffected. The patch blocks OUTPUT_CHARSET in secure execution mode, so update glibc through your distribution's package manager. The proof of concept has not been released.
