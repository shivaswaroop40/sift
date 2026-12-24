---
id: 9cf6851fab
title: Timezone analysis says publish CVEs Monday to Thursday, not Friday or Saturday
original_title: "Larson: How does your timezone affect CVE dwell times?"
url: https://lwn.net/Articles/1116171/
source: LWN
kind: news
section: security
date: "2026-12-24"
published_at: "2026-12-23T14:37:56.000Z"
authors:
  - jzb
comments: null
tags:
  - cve
  - security
  - disclosure
  - timezones
  - patch-tuesday
  - news
why_read: >-
  Larson's post explains the dwell-time metric and which publication days minimise the wait across
  regions.
rank: 6
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Seth Larson, security developer-in-residence for the Python Software Foundation, has analysed the dwell time of vulnerabilities, meaning the gap between a CVE's publication and the start of the next work period in a given timezone. He found Friday and Saturday show the highest discrepancy between timezones. On a Friday release, some regions still have working hours left, while others have already begun their weekend.

For anyone publishing advisories, the day of the week decides how long parts of the world wait before anyone can act on them. Monday through Thursday show lower discrepancies between timezones, which is why Patch Tuesday works as a convention. A Friday or Saturday publication pushes remediation for some regions into the following week.

Larson concedes it may not be possible to follow this advice for any given vulnerability. The useful part is the reminder that users around the world work different hours, and publication timing decides how soon each region can begin responding.
