---
id: e3518d5394
title: USB2Shell kernel flaw lets a crafted USB device run commands as root on Linux
original_title: USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without Login
url: https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-01"
published_at: "2026-12-01T07:38:25.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - linux-kernel
  - usb
  - privilege-escalation
  - usb2shell
  - drivesec
  - patching
  - news
why_read: >-
  Read the original for the Drivesec demonstration and, if the full article covers them, the
  affected kernel versions and patch details that this truncated excerpt lacks.
rank: 5
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers at Drivesec showed that a crafted USB device can make an unpatched Linux machine run an attacker's command as root. No one needs to log in, mount a drive or click anything. The flaw is named USB2Shell and sits in the Linux kernel.

The kernel scans a USB storage device the moment it is plugged in, before anyone signs in. That early scan is where the flaw is reached. The source says the fix went into the kernel in September. The text provided is cut off, so the CVE details and affected versions are not available here.

Physical access is the precondition, but it covers a lot of real setups. Kiosks, shared workstations, lock-screen laptops and servers in colocation or branch sites all accept USB input without a user session. If you run such systems, check whether the September kernel fix has reached your distribution builds.
