---
id: 77f80390ea
title: Honeypot with vulnerable Keycloak saw no Java4Shell exploits, mostly ASUS router attacks
original_title: Exposing a Vulnerable Keycloak Server to the Internet, (Fri, Dec 4th)
url: https://isc.sans.edu/diary/rss/33576
source: SANS ISC
kind: blog
section: threat-research
date: "2026-12-05"
published_at: "2026-12-04T17:26:31.000Z"
authors: []
comments: null
tags:
  - keycloak
  - java4shell
  - honeypot
  - asus
  - botnet
  - reconnaissance
  - blog
why_read: >-
  You get a breakdown of the traffic categories hitting an exposed Keycloak instance, with sample
  ASUS exploit requests you can compare against your own logs.
rank: 8
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Johannes Ullrich of SANS ISC exposed a Keycloak server vulnerable to Java4Shell (CVE-2026-114938), a memory corruption flaw in Java's BASE64 decoder, behind a mitmproxy. Of about 30,000 requests, 1,532 were specific to Keycloak. He saw no Java4Shell exploit attempts. He found 13 distinct BASE64 payloads, none related to the flaw.

Most Keycloak traffic was reconnaissance, including scans from Palo Alto's Cortex Xpanse. Only four requests tried to log in. The most common attack targeted ASUS routers: an authentication bypass using a malformed asus_token cookie, plus a SETROOTCERTIFICATE request that delivered a self-replicating botnet payload through base64-decoded shell commands on AICloud devices.

The result suggests that a newly announced, named vulnerability does not always draw immediate exploitation, even on an exposed and vulnerable target. Forgotten edge devices, such as an old ASUS router left on a network, are being actively exploited now and may be the likelier route in.

This is one honeypot over roughly two weeks, so it does not show that Java4Shell is not being exploited elsewhere. Other traffic included scans for .env and .git files, CMS admin panels, VPN appliances and Next.js/React payloads.
