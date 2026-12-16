---
id: 6b6e389505
title: Decades-old shadow-utils bug allows local privilege escalation via AccountsService
original_title: Local privilege escalation via AccountsService and shadow-utils
url: https://lwn.net/Articles/1114185/
source: LWN
kind: news
section: security
date: "2026-12-16"
published_at: "2026-12-15T14:56:23.000Z"
authors:
  - jzb
comments: null
tags:
  - security
  - privilege-escalation
  - shadow-utils
  - accountsservice
  - linux
  - news
why_read: >-
  Colomar's announcement lists every fixed shadow-utils version and states how old the bug is, which
  is what you need to plan a patch.
rank: 1
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Alejandro Colomar has announced a local privilege escalation in shadow-utils when it is used alongside the AccountsService D-Bus service. Fixed versions are released for eight branches, from 4.13.1 through 4.20.5. The underlying bug is decades old, so any deployed version of shadow-utils should be assumed vulnerable.

AccountsService is common on current Linux systems, so the immediate-upgrade advice likely applies to most desktop installs. shadow-utils provides the standard user account tools, so it is present on nearly every Linux distribution. A local privilege escalation means an unprivileged user on the machine can gain elevated privileges.

The announcement does not describe the exploit mechanism, so the exact route from AccountsService into shadow-utils is not spelled out. For systems without AccountsService the urgency is lower, but Colomar still advises upgrading soon rather than leaving the old code in place.
