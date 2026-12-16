---
id: 1f37f3dca9
title: Kubernetes and etcd reject sorona.xyz as an unauthorised vulnerability disclosure channel
original_title: Joint Statement on sorona.xyz and Vulnerability Disclosures
url: https://kubernetes.io/blog/2026/12/15/sorona-statement/
source: Kubernetes Blog
kind: blog
section: security
date: "2026-12-16"
published_at: "2026-12-15T00:00:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - etcd
  - vulnerability-disclosure
  - security
  - bug-bounty
  - blog
why_read: >-
  The statement lists the exact authorised reporting channels and quotes the licence terms that let
  Sorona sell your disclosure to third parties.
rank: 7
interest_score: 6.7
depth_score: 5
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

On 10 December the Kubernetes Steering Committee, Security Response Committee, SIG Security and the etcd Product Security Committee learned that sorona.xyz was presenting itself as a disclosure channel offering bounties for Kubernetes and etcd vulnerabilities. They asked the site to delist both projects. The only authorised routes remain email to the Security Response Committee or HackerOne for Kubernetes, and the GitHub security reporting form for etcd. The Security Response Committee is the sole CVE Numbering Authority for both projects.

The committees were never contacted before inclusion. Sorona's terms grant a worldwide, irrevocable, sublicensable licence to use, modify and sell submissions, and to share them with third parties including intelligence partners. A report could therefore be sold to anyone, including bad actors, and might never reach the project, leaving an exploitable bug in the wild. Reporters also lose the ability to disclose publicly after a set period.

Other projects in the ecosystem and beyond were listed and have issued their own statements. Sorona has since paused its programme for an undefined period. The committees have had no communication with the site and do not know its plans. Anyone who reported a Kubernetes or etcd vulnerability through sorona.xyz should report it directly to the projects. The committees are not aware of any disclosures received from the site.
