---
id: "5385161e92"
title: Kaspersky links EAGERBEE, ShadowRelay and PhantomNet in attacks on Russia and Belarus
original_title: >-
  From EAGERBEE to PhantomNet 2026: tracing the links between backdoors and the HelloNet campaign in
  attacks on Russia
url: https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/
source: Securelist
kind: research
section: threat-research
date: "2026-12-04"
published_at: "2026-12-03T07:00:00.000Z"
authors:
  - Anton Kargin
  - Konstantin Isakov
comments: https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/#respond
tags:
  - eagerbee
  - phantomnet
  - shadowrelay
  - hellonet
  - backdoor
  - apt
  - research
why_read: >-
  The full report has indicators of compromise, the HiveMind command set, the PhantomNet version
  analysis and the reconstructed post-exploitation steps, though the excerpt supplied here is
  truncated.
rank: 3
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Kaspersky found several dozen hosts in Russia and Belarus infected with EAGERBEE, a modular backdoor used by Chinese-speaking groups. The initial infection vector is unknown. Telemetry showed a previously undocumented plugin, named HiveMind, loaded into the memory of an svchost.exe process. It supports more than 50 commands, most with three or four subcommands, and has been used since at least July 2024.

In about a third of cases, attackers also deployed the ShadowRelay modular implant. Kaspersky ties ShadowRelay to the earlier HelloNet campaign, which used the ViPNet update system. It also found a new PhantomNet version in HelloNet that was used to install EAGERBEE and ShadowRelay. Two new ShadowRelay plugins, a shell and a file plugin, were identified.

EAGERBEE persists as a service-registered DLL in System32, such as zomnet.dll and imsman.dll, run via svchost.exe -k netsvcs. The plugin arrives over TLS, is XOR-decoded with a 0xB2 key and a position offset, decompressed with zlib, then reflectively loaded. These details give defenders concrete artefacts to hunt for, including service names Ntmssvc and Irmon.
