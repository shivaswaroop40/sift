---
id: ab747d9db4
title: BunkerBuster Linux kernel flaw lets attackers bypass IPv6 firewall rules
original_title: New BunkerBuster Linux kernel flaw lets attackers bypass firewalls
url: >-
  https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-30"
published_at: "2026-12-30T08:14:11.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - linux
  - kernel
  - netfilter
  - ipv6
  - firewall-bypass
  - vulnerability
  - news
why_read: >-
  The original details the reassembly bug, shows a video demo of the SSH bypass, and gives the
  sysctl settings for a temporary IPv6 mitigation.
rank: 7
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Ikotas Labs, a Tokyo-based security firm, has disclosed a 12-year-old flaw in the Linux kernel's Netfilter subsystem. It is tracked as CVE-2026-157642 and dubbed BunkerBuster. When the kernel reassembled a fragmented IPv6 packet with certain extension headers, it could record the wrong position for the transport header, which holds the destination port. An attacker can exploit this mismatch so the firewall sees permitted traffic while the TCP stack reads the real destination port.

The researchers reproduced the bypass on Ubuntu and Arch Linux. In a proof of concept against Ubuntu 24.04 LTS running Linux 6.8.0-147-generic, ip6tables allowed ICMPv6 and dropped external connections to TCP port 2222. A normal connection attempt timed out. Traffic sent via BunkerBuster bypassed the block, returned the OpenSSH banner, and allowed a login as a regular user. The flaw potentially affects virtually all Linux distributions, so blocked services on unpatched hosts are reachable over IPv6.

Exploitation requires fragmented IPv6 packets from the internet to reach an unpatched host, and success depends on what other traffic the firewall permits. Fixes that preserve the correct transport header offset during reassembly are already in Linux 6.6.166, 6.12.123, 6.18.69, 7.3.10 and 7.4, with backports to older supported kernels expected. Until distros ship patches, disabling IPv6 via sysctl removes the exposure, but Red Hat warns this breaks applications, services and container networks that depend on IPv6.
