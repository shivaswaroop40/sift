---
id: 2e6df4913a
title: GL.iNet admits its own reverse shells on customer routers were part of breach response
original_title: GL.iNet admits using reverse shells on routers during breach response
url: >-
  https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/
source: BleepingComputer
kind: news
section: incidents
date: "2026-12-06"
published_at: "2026-12-05T15:05:15.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - gl-inet
  - goodcloud
  - reverse-shell
  - routers
  - kvm
  - incident-response
  - news
why_read: >-
  The article sets out what GL.iNet has and has not disclosed, plus the researchers' disputed
  claims, which helps you judge whether your devices' logs show attacker or vendor activity.
rank: 1
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

GL.iNet has confirmed that reverse-shell connections to 170.39.226.219 between 20 and 21 November came from its own investigation and remediation, not the attackers. Researchers had assumed they were malicious. The company says attackers exploited a permission error in GoodCloud's messaging service to send unauthorised commands, which it fixed on 20 November.

RemoteToHome Consulting found suspicious activity on 152 of 183 routers, including 24 root reverse shells, 47 with an older persistent backdoor and 81 showing remote command execution. It claims GL.iNet used the same AstroWarp/SD-WAN command injection flaw as the attackers. It also says the connections were unencrypted, and in lab tests a party able to redirect them could get root.

If you run GL.iNet devices, some indicators of compromise in your logs may be the vendor's own activity, so triage needs care. Some routers kept trying the connections for days after the stated remediation period. RemoteToHome found no evidence of interception by third parties. GL.iNet has not said what commands it ran, how many devices it touched, or whether owners consented.

Some KVM devices had GoodCloud enabled by default, even before linking to an account. GL.iNet has released firmware updates and advises changing exposed credentials. Suspected compromised devices should be reflashed without keeping settings. An independent firmware and code review and a forensic investigation are under way.
