---
id: 137c5a381b
title: OpenWrt 25.12.7 fixes unauthenticated root command execution in uHTTPd
original_title: OpenWrt 25.12.7 fixes critical vulnerability
url: https://lwn.net/Articles/1115634/
source: LWN
kind: news
section: security
date: "2026-12-22"
published_at: "2026-12-21T19:48:17.000Z"
authors:
  - jzb
comments: null
tags:
  - openwrt
  - uhttpd
  - security
  - routers
  - vulnerability
  - news
why_read: >-
  The original gives the affected uhttpd version, the IPv6 firewall bypass CVE, and the practical
  trade-offs between a package update and a full reflash.
rank: 7
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

OpenWrt has released version 25.12.7 of its router distribution. The release fixes several security problems, most seriously a flaw in the uHTTPd web server that lets anyone who can reach the web interface run commands as root without authentication. Default firewall settings block uHTTPd from the WAN, but an attacker with access to the LAN, or any other network allowed to reach the interface, could execute commands as root.

Anyone running OpenWrt on a router or access point is exposed to unauthenticated root on the device that carries all their traffic. The release also includes a kernel update fixing an IPv6 firewall bypass, CVE-2026-139281, so patching only the web server leaves other holes open. The project strongly recommends updating.

Commenters note a minimal fix exists for the uHTTPd flaw. Updating the uhttpd package to 2026.11.05~93b05e0b and rebooting covers it without reflashing. However, most devices run squashfs with an OverlayFS, so replacing base-image packages consumes extra flash space that small routers may not have. Attendedsysupgrade in 25.12 can build and install a custom image with all installed packages from LuCI.
