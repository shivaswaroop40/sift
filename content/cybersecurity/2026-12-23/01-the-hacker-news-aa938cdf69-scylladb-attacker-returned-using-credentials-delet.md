---
id: aa938cdf69
title: ScyllaDB attacker returned using credentials deleted from Jenkins but still valid
original_title: Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins
url: https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
source: The Hacker News
kind: news
section: incidents
date: "2026-12-23"
published_at: "2026-12-23T10:00:46.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - scylladb
  - jenkins
  - credentials
  - revocation
  - incident-response
  - news
why_read: >-
  NebuSec's findings on how credentials deleted from Jenkins stayed valid at the issuing services,
  and what that means for revocation after a breach.
rank: 1
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

The attacker who broke into Scylla Cloud last week regained access on Saturday. NebuSec, the incident response firm ScyllaDB hired, said the intruder used credentials stolen from the company's Jenkins build server. ScyllaDB had already deleted those credentials from Jenkins. The services that issued them still accepted them, so the deletion did not stop the attacker.

The failure was one of revocation, not storage. Removing a secret from a build server does not invalidate it. Only the issuing service can do that. Teams that respond to a breach by scrubbing credentials from CI systems may believe the exposure is closed while the tokens remain live. Any credential found on a compromised build server should be treated as valid until the issuing service rejects it.

The report is partial. It does not say how the attacker first entered Scylla Cloud last week. It establishes only that the intruder held credentials from the Jenkins build server, and that deleting them there did not end the exposure. The initial intrusion path remains unclear in the material published so far.
