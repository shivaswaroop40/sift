---
id: 184c5bf33e
title: New Rekoobe Linux backdoor masquerades as iscsistatd with XOR-hidden config
original_title: A new Rekoobe variant seen in the wild
url: https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/
source: Securelist
kind: research
section: threat-research
date: "2026-12-18"
published_at: "2026-12-18T08:00:20.000Z"
authors:
  - Cristian Souza
  - Kaspersky Security Services
comments: https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/#respond
tags:
  - rekoobe
  - linux-backdoor
  - malware-analysis
  - process-masquerading
  - selinux
  - research
why_read: >-
  You get the full reverse engineering of the sample, its supported commands, guidance on detecting
  and terminating it in your environment, and indicators of compromise.
rank: 12
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Kaspersky GERT found an ELF 64-bit Linux binary during an incident response engagement. Analysis identifies it as a new variant of Rekoobe, a family built on the open-source Tiny SHell backdoor. The sample embeds a 0x200-byte configuration between 0x55aa markers and decodes it with a fixed XOR key of 0xAA. The decoded command line runs the process as iscsistatd, listening on all interfaces on TCP port 35895, with a secret protecting the channel.

The variant adds features that make it harder to find on a running system. It spoofs process arguments, disables core dumps and changes its SELinux context. The ELF section table was removed to complicate disassembly, though the binary is not packed, so entropy stays moderate. Because the configuration holds no remote address, the attacker connects inbound to the compromised host rather than calling out.

The artifact accepts 23 command-line options. These cover listening, connect-back and relay modes over TCP, UDP or SCTP, with AES protecting traffic by default and an option to swap in single-byte XOR. It can create a hidden tmpfs, defaulting to /usr/share/<random> at 256 MB, and uses a lock socket at /var/run/<name>.lck. One quirk aids hunting. If an environment variable named O holds a value starting with O, the malware prints its decoded command line and exits.
