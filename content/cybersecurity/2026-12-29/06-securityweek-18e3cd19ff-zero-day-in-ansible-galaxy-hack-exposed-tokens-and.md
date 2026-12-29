---
id: 18e3cd19ff
title: Zero-day in Ansible Galaxy hack exposed tokens and admin credentials in public logs
original_title: Red Hat Investigating Ansible Galaxy Hack
url: https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/
source: SecurityWeek
kind: news
section: cloud-and-supply-chain
date: "2026-12-29"
published_at: "2026-12-29T13:00:19.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - ansible-galaxy
  - red-hat
  - zero-day
  - credential-exposure
  - supply-chain
  - news
why_read: >-
  The original report outlines the Ansible Galaxy compromise and the credential exposure Red Hat is
  now investigating.
rank: 6
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Red Hat is investigating a hack of Ansible Galaxy, the platform it runs for sharing automation collections. A zero-day flaw let the attacker run code during collection imports. That code execution exposed API tokens, GitHub tokens, and admin credentials, and the secrets appeared in public logs.

The credentials were readable by anyone who could reach those logs. Teams that publish collections on Galaxy, or that hold API or GitHub tokens tied to it, should treat those secrets as exposed and rotate them. The report gives no timeline for the attack, so the safe assumption is that the tokens were exposed until Red Hat says otherwise.

The reporting is thin. It does not say whether the zero-day is patched, how long the credentials sat in public logs, or how many accounts are affected. Red Hat's investigation should settle those questions, and its advisories are the place to watch for confirmation.
