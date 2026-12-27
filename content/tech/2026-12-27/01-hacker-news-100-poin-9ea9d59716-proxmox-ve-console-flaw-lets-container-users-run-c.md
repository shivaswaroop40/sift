---
id: 9ea9d59716
title: Proxmox VE console flaw lets container users run commands as root on the host
original_title: Proxmox VE flaw lets container console users run commands as root on the host
url: https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-27"
published_at: "2026-12-26T17:35:31.000Z"
authors:
  - acossta
comments: https://news.ycombinator.com/item?id=51063954
tags:
  - proxmox-ve
  - containers
  - privilege-escalation
  - spice
  - integer-overflow
  - virtualisation
  - community
why_read: >-
  Get the overflow arithmetic, patch diff, exact exposure requirements and unaffected consoles, with
  clear limits on what was reproduced.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: kimi-k3
---

Proxmox released spiceterm 3.4.3 on 22 December 2026 to fix CVE-2026-157312, one of five console vulnerabilities. An integer overflow in the SPICE terminal process, which runs as root on the host, can let an account with console access to one container corrupt host memory. Proxmox’s advisory reports root command execution on two Proxmox VE 9.3 hosts. StepSecurity reproduced the memory corruption and verified the fix, but did not attempt code execution; the researcher has not published an exploit.

The client supplies console width and height without adequate validation. The screen code caps them at 2560 by 1440 pixels, but the terminal uses the original values. In the advisory’s example, a request for 563,714,472 by 1,024 pixels produces a 90,194,315,520-cell calculation whose 32-bit product allocates 2,304 cells, while bounds checks retain the huge dimensions. Text from the attacker’s container shell then writes beyond the buffer. This turns VM.Console, included in the PVEVMUser role, into a potential host-root path.

Exploitation requires VM.Console on a container, a shell inside it, and access to API port 8006 and SPICE proxy port 3128. The fix clamps dimensions before either component uses them and handles zero and undersized requests. VM SPICE consoles and xterm.js consoles are unaffected, but xterm.js being the container default is no protection because SPICE can be requested through the API. Proxmox VE 8 was out of support, with no fixed package in pve-no-subscription as of 24 December. StepSecurity found no reports of active exploitation by 25 December.
