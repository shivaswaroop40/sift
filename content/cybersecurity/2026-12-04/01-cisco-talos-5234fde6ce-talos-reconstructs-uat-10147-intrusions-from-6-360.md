---
id: 5234fde6ce
title: Talos reconstructs UAT-10147 intrusions from 6,360 files on an exposed server
original_title: "Countering AI with AI: Reconstructing UAT-10147’s observed operational attack chain"
url: >-
  https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/
source: Cisco Talos
kind: research
section: threat-research
date: "2026-12-04"
published_at: "2026-12-03T11:00:00.000Z"
authors:
  - Joey Chen
comments: null
tags:
  - uat-10147
  - cisco-talos
  - ai-assisted-attacks
  - threat-intelligence
  - forensics
  - arcgis
  - research
why_read: >-
  It offers a worked example of an LLM-assisted forensic workflow on a large open directory, with
  candid limits on authorship attribution and on how much of the scanning led to compromise.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Cisco Talos analysed 6,360 files from an exposed UAT-10147 server, about 15GB in total. They included target lists, exploit scripts, password dictionaries, execution logs and web shells. Target data covered 656,857 network targets, 20,427 of them marked high interest, with much activity in Asia-Pacific. Talos traced one operation against a Vietnamese government server, covering reconnaissance, credential attacks and attempts against web applications and ArcGIS services.

The logs show extensive scanning, but evidence of successful compromise and persistence was limited. Talos also found an unsuccessful RSA key recovery attempt. It assessed 209 files as likely AI-assisted creation. The remaining files were mixed, inconclusive or only possibly AI-assisted. This follows an August 2026 Talos report on the group's AI-assisted tools against web servers.

Talos used scripts to reduce the data to a roughly 1MB structured summary, then used LLMs to summarise scripts, link tools to logs and build timelines. Researchers checked results against the original files. The LLM did well on descriptive and diagnostic tasks. Conclusions about intent, next actions, authorship and remediation needed much more human review because of unsupported inference.

Talos says code-level methods for spotting AI-written code degrade in live cybercrime cases. They struggle across languages and exploit libraries, and human refactoring undermines them. The post argues the LLM workflow speeds up structured analysis but does not replace forensic validation or establish compromise or attribution.
