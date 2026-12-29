---
id: b3f54499de
title: Zero-day compromise took Ansible Galaxy offline, Red Hat confirms
original_title: Major breach of Ansible's official registry
url: https://lava.security/blog/ansible-galaxy-compromise
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-29"
published_at: "2026-12-28T17:00:54.000Z"
authors:
  - geerlingguy
comments: https://news.ycombinator.com/item?id=51090466
tags:
  - supply-chain
  - ansible
  - security
  - zero-day
  - registry
  - community
why_read: >-
  The original gives the timeline, the integrity-check procedure and the specific dates for auditing
  anything pulled from Galaxy.
rank: 1
interest_score: 8.3
depth_score: 8
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Lava Security discovered on 26 December 2026 that an attacker had exploited a zero-day vulnerability to compromise Ansible Galaxy's production infrastructure. The attack itself dates to 7 December. Lava reported it to Red Hat the same day, and Galaxy has been offline since. On 28 December the Ansible Community team publicly confirmed a security incident and said the site will stay offline during the investigation.

Galaxy is the public registry for Ansible collections and roles, with thousands of collections and hundreds of millions of downloads. Automation code runs with some of the highest privileges in an organisation, and a single workflow can change thousands of servers, network devices and storage systems. A compromised collection inherits those privileges. Version pinning does not help here, because it cannot guarantee that code fetched from a compromised registry matches the release you originally reviewed.

The practical advice is to inventory anything pulled from Galaxy since 7 December, including artefacts fetched by CI/CD pipelines, internal repositories and third-party mirrors. Preserve build logs and cached archives. Verify integrity against what you saved at build time, not a fresh download, by comparing SHA-256 checksums with the ones you recorded, or checking signed manifests against a trusted key. A checksum mismatch is not proof of tampering, since repackaging can change it, but an unexplained difference means treating the affected systems as compromised and rotating credentials.

Lava suggests the attacker's speed raises the possibility that AI tools were used. No evidence for that claim appears in this brief, so treat it as speculation. Lava says it published full technical details on 29 December and will update the article as the investigation continues.
