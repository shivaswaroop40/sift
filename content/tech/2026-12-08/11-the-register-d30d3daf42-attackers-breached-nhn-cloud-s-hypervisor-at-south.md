---
id: d30d3daf42
title: >-
  Attackers breached NHN Cloud's hypervisor at South Korea's national AI datacentre via an outdated
  Nvidia driver
original_title: Korea’s national AI datacenter cracked through an insecure Nvidia driver
url: >-
  https://www.theregister.com/security/2026/12/08/koreas-national-ai-datacenter-cracked-through-an-insecure-nvidia-driver/5315179
source: The Register
kind: news
section: security
date: "2026-12-08"
published_at: "2026-12-08T01:44:54.000Z"
authors:
  - Simon Sharwood
comments: null
tags:
  - nvidia
  - hypervisor
  - data-breach
  - datacentre
  - south-korea
  - patching
  - news
why_read: >-
  The original is a short account of the disclosure, the two IP addresses to check for, and the
  context around South Korea's sovereign AI datacentre plans.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

NHN Cloud disclosed on Sunday that unknown attackers got into its systems, installed malware and compromised a hypervisor at the Gwangju datacentre cluster, South Korea's designated national AI facility. Customer VMs sent traffic to the open internet for reasons the company has not explained. It appears NHN Cloud had not updated drivers known to be insecure. The attack is thought to have happened early on 29 November.

The company says data leaked, but not personal information, and it is notifying customers of their losses. It deleted leaked credentials, though it has not said whether they were taken in this attack or earlier. Some nodes were powered off and isolated because they were used as attack relay points. Customers should look for traffic to 84.32.70.155 and 66.165.226.43.

For anyone running GPU hosts under a hypervisor, the point is that driver patching sits in the trust boundary. A flaw in a vendor driver on the host gave a route to the hypervisor, and from there to guests. The report names no CVE, driver version or attack chain, and NHN Cloud is still establishing the details, so the mechanism is thin.
