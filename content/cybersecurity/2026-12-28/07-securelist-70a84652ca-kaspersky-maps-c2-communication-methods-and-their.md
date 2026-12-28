---
id: 70a84652ca
title: Kaspersky maps C2 communication methods and their network signatures
original_title: What happens after infection? A look at common C2 communication methods
url: https://securelist.com/tr/how-malware-communicates-with-c2-servers/122579/
source: Securelist
kind: research
section: threat-research
date: "2026-12-28"
published_at: "2026-12-28T11:00:16.000Z"
authors:
  - Valery Akulenko
  - Denis Savenkov
  - Alexander Chudnov
  - Kirill Rassokhin
comments: https://securelist.com/tr/how-malware-communicates-with-c2-servers/122579/#respond
tags:
  - c2
  - malware
  - detection
  - beaconing
  - reverse-shell
  - tunneling
  - research
why_read: >-
  Traffic signatures and real campaign examples for each major C2 method, ready to turn into
  detection rules.
rank: 7
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Securelist has published an analysis of how malware talks to command-and-control servers. It covers reverse connections, bind connections and beaconing, plus rarer methods such as dead drop resolvers, peer-to-peer links and domain fronting. Each method is illustrated with traffic captures from frameworks including Metasploit and AdaptixC2, and paired with real attack examples.

The detection angle is the useful part. Reverse connection traffic specifies which shell will be used, which can anchor a network rule. Beaconing at fixed intervals with a shared request structure forms a clear pattern. Bind connections are rare because NAT blocks inbound sessions and they often need configuration changes on the victim.

Two campaigns show how attackers adapt. The 4BID group used Microsoft Dev Tunnels to emulate a bind shell, opening ports and building a tunnel disguised as legitimate Microsoft traffic. Hacking Cat's Gorilla RAT multiplexes TCP tunnels over a single WebSocket session, forwarding operator connections to internal services such as RDP. Files travel as Base64 inside JSON messages.
