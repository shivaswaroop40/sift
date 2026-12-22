---
id: adb151fc20
title: Cloudflare 1.1.1.1 will stop resolving for Belgian IPs from 9 January 2027
original_title: "1.1.1.1 Leaves Belgium: What About Your IoT Devices&#x3f;, (Tue, Dec 22nd)"
url: https://isc.sans.edu/diary/rss/33648
source: SANS ISC
kind: blog
section: cloud-and-supply-chain
date: "2026-12-22"
published_at: "2026-12-22T06:48:16.000Z"
authors: []
comments: null
tags:
  - dns
  - cloudflare
  - iot
  - belgium
  - court-order
  - nftables
  - blog
why_read: >-
  The original gives tcpdump and log-search commands, an Unbound always-refuse test setup and an
  nftables redirect for finding and fixing devices that depend on 1.1.1.1.
rank: 11
interest_score: 5.3
depth_score: 5
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

From 9 January 2027, Cloudflare's public resolver 1.1.1.1 will stop returning valid answers to Belgian IP addresses. A Brussels commercial court ordered Cloudflare, Google and Cisco to block illegal sports streaming sites on their public resolvers, after complaints from DAZN and The 12th Player, with penalties up to €100,000 per day. Cisco OpenDNS already stopped on 17 December 2026. Google remains available. DNS Belgium estimates 9.4% of Belgian users rely on Cloudflare's resolver. Only the public resolver is affected; WARP and Zero Trust keep working.

The operational risk sits with devices that cannot reconfigure. The author found two IoT devices on his own network using 1.1.1.1, including a home battery. Hardcoded resolvers ignore DHCP changes, and a device that cannot resolve names may lose monitoring, remote control, smart charging or firmware updates. A vendor can ship new firmware, but the device must first resolve the update server's name. Cloudflare warns some devices may have to be replaced.

Cloudflare will return a DNS error rather than drop packets, and client failover behaviour varies. Some accept the error, others retry in a loop and flood logs. Monitoring can mislead, since 1.1.1.1 may still answer pings while DNS fails. The block follows source IP, so Cloudflare expects side effects in northern France and the southern Netherlands, and VPN exits or central breakouts may be affected outside Belgium. Expect rogue resolvers and fake DNS fix tools once users hunt for quick fixes.

To find affected devices, capture on the internal firewall interface before NAT for at least 24 hours, covering ports 53, 853 and 443, and search firewall and Zeek logs for 1.1.1.1, 1.0.0.1 and the Cloudflare IPv6 addresses. Review forwarders on internal resolvers such as BIND, Unbound, dnsmasq, Pi-hole and Active Directory. For plain DNS devices that cannot be changed, nftables can redirect traffic to 1.1.1.1 and 1.0.0.1 to a local resolver.
