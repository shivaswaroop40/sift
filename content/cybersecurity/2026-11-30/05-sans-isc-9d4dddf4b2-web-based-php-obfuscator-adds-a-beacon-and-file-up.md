---
id: 9d4dddf4b2
title: Web-based PHP obfuscator adds a beacon and file-upload backdoor to output
original_title: Backdoored PHP Obfuscator, (Sun, Nov 29th)
url: https://isc.sans.edu/diary/rss/33556
source: SANS ISC
kind: blog
section: cloud-and-supply-chain
date: "2026-11-30"
published_at: "2026-11-29T21:02:10.000Z"
authors: []
comments: null
tags:
  - php
  - obfuscation
  - backdoor
  - webshell
  - supply-chain
  - sans-isc
  - blog
why_read: >-
  The post shows the deobfuscated payload and the two indicators, the siyahi.top URL and the mrz.php
  filename, which you can search for in code and web logs.
rank: 5
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

SANS ISC's Johannes Ullrich analysed obfuscator[.]tools, a web-based PHP obfuscator reported by Patrick Scholing of DNSBunker.org. Using the "Legacy STT" method, a one-line test script came back as a base64 and gzip blob run through eval. Swapping eval for print revealed extra code wrapped around the original line.

The added code does two things. It posts the full URL of the page it runs on to siyahi.top/ghost/. It also adds a file fetch feature triggered by a "mrz" GET parameter, which downloads content from an attacker-supplied URL and writes it to mrz.php. That gives remote code execution to anyone who knows the parameter.

The original code still runs, so the output appears to work normally. Obfuscation hides the extra lines from casual review. Anyone who pasted code into this tool and deployed the result may have a webshell dropper and a beacon exposing their site's address.

The command and control site looks like a compromised construction company website, though the author notes it may be a decoy. Ullrich seeded the collector with a test URL but saw no callback after about an hour. That is not evidence either way.
