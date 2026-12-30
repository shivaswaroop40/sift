---
id: 68219c34eb
title: netcup VPS customers must power cycle servers to patch QEMU VM escape flaw
original_title: QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough
url: https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-30"
published_at: "2026-12-29T16:07:53.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - qemu
  - vm-escape
  - netcup
  - virtualisation
  - patching
  - news
why_read: >-
  The original carries netcup's customer notice on the QEMU escape flaw and the power-cycle
  requirement for applying the fix.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

German hosting provider netcup has told customers to switch their virtual servers off and back on to apply a fix for a high-severity flaw in QEMU, the virtualisation layer beneath its VPS products. The flaw lets an attacker with admin rights inside a virtual machine run code on the host machine. The provider states that a reboot issued from inside the guest does not apply the fix.

This is a guest-to-host escape, the failure mode multi-tenant virtualisation exists to prevent. An attacker with admin rights in one tenant's VM could reach the host and, from there, other customers' instances. The remediation detail matters as much as the flaw. The fix only takes effect when a server is switched off and back on, and a reboot from inside the guest does not count.

The available text is truncated. It does not name a CVE, the affected QEMU versions, or the component at fault, and the provider's stated next step is cut off mid-sentence. The confirmed facts are the severity rating, the escape capability, and the power-cycle requirement.
