---
id: 926c1a0369
title: Fake IT support campaign exfiltrated 43.8 GB to Azure in 80 minutes
original_title: Fake IT support hackers moved 44 GB of data to the cloud in 80 minutes
url: >-
  https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-31"
published_at: "2026-12-30T15:26:18.000Z"
authors:
  - Ionut Ilascu
comments: null
tags:
  - synkloader
  - social-engineering
  - azcopy
  - data-exfiltration
  - azure
  - news
why_read: >-
  You will get Unit 42's indicators of compromise, the exact AzCopy exfiltration behaviour, and the
  full SynkLoader delivery chain.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Unit 42 researchers observed attackers using variants of the SynkLoader backdoor in fake IT support campaigns between 20 November and 10 December. The actor contacted employees through external chats and voice calls, and tricked them into running remote support tools, malicious payloads and shell commands. At one organisation the team confirmed three intrusions. In two of them, the attacker ran an identical AzCopy command and uploaded about 43.8 GB to Azure storage in roughly 80 minutes.

The exfiltration used a legitimate Microsoft utility, so it may not trip defences tuned for malware. The collection was selective rather than bulk. It targeted 28 files modified since 1 January 2019, across 28 file extensions tied to Outlook mailboxes, Office documents, database backups, QuickBooks files and AutoCAD drawings. Watching for AzCopy invocations that point at unfamiliar cloud storage endpoints would catch this pattern.

The delivery chains abuse trusted binaries. In one intrusion, a script named DefenderUpdate.bat, fetched from Azure storage, unpacked a portable Python copy into a random nine-character folder under %LOCALAPPDATA% and launched SynkLoader as nn.py through pythonw.exe. A later intrusion used msiexec.exe to run an installer called FactAuth, which queried the Sepolia Ethereum test network through a legitimate service. An October report by the MSP Tuxxin tied the FactAuth name to an installer that pulled its C2 address from a Sepolia smart contract.

Expel documented SynkLoader in August, after an attacker passed an installer off as a PowerShell Cleaner over Microsoft Teams, and attributed the toolkit with low-to-medium confidence to a ransomware group or an access broker. The scope of the current campaign is unclear. Systems at two further organisations connected to or looked up the attacker's staging and C2 infrastructure. Unit 42's report includes indicators of compromise for the droppers, cloud endpoints, C2 servers and file names.
