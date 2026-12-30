---
id: 754ffe8058
title: 26-year-old glibc OUTPUT_CHARSET bug gives local root through su error messages
original_title: A 26-year-old glibc bug that gives you root without a password
url: https://wakefield.co/research/glibc-local-privilege-escalation
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-30"
published_at: "2026-12-29T20:01:30.000Z"
authors:
  - MrFinch
comments: https://news.ycombinator.com/item?id=51109070
tags:
  - glibc
  - privilege-escalation
  - format-string
  - setuid
  - security
  - community
why_read: >-
  You get the full chain from an unchecked getenv call to a root shell, including the commits, the
  UTF-7 null-terminator trick and the exploit recipe.
rank: 1
interest_score: 8.7
depth_score: 9
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Researchers at Wakefield found a format string vulnerability in glibc itself. Setting OUTPUT_CHARSET to a crafted UTF-7 value and LANGUAGE=de, then running su with an invalid option, produces a translated error message that runs past its null terminator into attacker-controlled bytes. getopt then passes that string to fprintf as the format string. Their exploit, written for a couple of cents, drops a root shell on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch. Most systems are still vulnerable.

The root cause is environment handling from 1999. OUTPUT_CHARSET arrived in glibc in August 1999 without the setuid check that LANGUAGE had been given a year earlier, so glibc calls getenv() on it even in privileged processes. It was also absent from unsecvars.h, the list of variables removed before a setuid program starts, when that list was added in September 2000. The list now holds 34 names in glibc 2.44 and still omits OUTPUT_CHARSET.

Exploitability hinges on two changes from 2020. A July 2020 rewrite of the iconv character-set parser, shipped in glibc 2.32, copies the character set name onto the heap. A September 2020 change, in glibc 2.33, made gettext use that parser for OUTPUT_CHARSET so options like UTF-8//TRANSLIT would work. The translated message can land in memory the parser had just used, placing attacker bytes directly after it. UTF-7 also encodes the null terminator as printable +AA, so printf keeps reading past the end of the message.
