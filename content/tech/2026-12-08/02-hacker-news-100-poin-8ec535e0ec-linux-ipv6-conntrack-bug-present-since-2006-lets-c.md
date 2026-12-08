---
id: 8ec535e0ec
title: Linux IPv6 conntrack bug present since 2006 lets crafted packets slip past stateful firewalls
original_title: 21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets
url: >-
  https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-08"
published_at: "2026-12-07T21:20:41.000Z"
authors:
  - talboren
comments: https://news.ycombinator.com/item?id=50800830
tags:
  - linux-kernel
  - netfilter
  - ipv6
  - cve
  - firewall
  - patching
  - community
why_read: >-
  The post gives the exact wraparound mechanism, the fixed kernel versions per branch and the distro
  patch status, which together let you check your own fleet.
rank: 2
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CVE-2026-139281 (CVSS 9.1) affects IPv6 fragment reassembly in Netfilter's nf_conntrack_reasm.c. The find_prev_fhdr() function stores a Next Header offset in a u8. A long chain of extension headers pushes the offset past 255 and it wraps to zero. ANSSI researchers found it. The bug dates from kernel 2.6.15 in January 2006.

The wrapped offset makes conntrack record a different transport tuple from the one the kernel delivers. The source's example is a packet logged as UDP port 53 but delivered to UDP port 9999. Stateful iptables or nftables rules then pass traffic they should block. No authentication is needed, and the attacker controls the header layout, so the attack is deterministic with no race.

Anything running IPv6 with stateful rules and the nf_defrag_ipv6 module loaded is potentially exposed, including hosts, VMs and containers. Fixes exist in 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 and 7.3.6. Distribution status is uneven. RHEL 8 and AlmaLinux are fixed, RHEL 9 and 10 are pending, Debian Bookworm and Trixie are vulnerable, and Ubuntu fixes are pending evaluation.

There is no public proof-of-concept and no reported exploitation yet. The workarounds are to disable IPv6 where it is not needed or to drop IPv6 fragments at the network border. The article is from a vendor that sells vulnerability tooling, and the closing section is a pitch for it.
