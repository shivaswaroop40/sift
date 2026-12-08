---
id: 55037df1e1
title: NHN Cloud confirms hypervisor breach via NVIDIA GPU driver flaws
original_title: Hackers exploit NVIDIA driver flaws in NHN Cloud hypervisor breach
url: >-
  https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-08"
published_at: "2026-12-07T22:15:18.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - nhn-cloud
  - nvidia
  - hypervisor
  - gpu-drivers
  - cloud-breach
  - privilege-escalation
  - news
why_read: >-
  You get the indicators of compromise, the containment steps NHN Cloud took, and the list of recent
  NVIDIA driver CVEs to check against your own GPU hosts.
rank: 6
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

NHN Cloud, a South Korean provider with more than 7,200 customers, says attackers exploited vulnerabilities in NVIDIA GPU drivers to breach containers in its Gwangju region. The first intrusion attempt was recorded on November 29. The company is still working out when the breach actually happened. It has reported the incident to KISA and is notifying affected customers.

The company found traces of external communications involving some customer instances on the compromised hypervisor. It has not confirmed any exfiltration of personal information. Its response included blocking the attacker's IP addresses, disabling the API of a compromised management tool, isolating nodes used in the attack and revoking privileges believed to have leaked.

Customers are advised to check for traffic to 84.32.70[.]155 and 66.165.226[.]43. This matters for anyone running GPU workloads on shared or multi-tenant hosts, since the entry point was the driver layer. The specific vulnerabilities used remain unknown.

Five high-severity NVIDIA GPU Display Driver flaws for Linux and Windows were disclosed on September 30 (CVE-2026-47503, -47496, -47597, -47591 and -47501). Most allow code execution or privilege escalation. The source does not say any of these were used in the attack. NHN Cloud also reported a separate DDoS attack on its KR2 region on December 4.
