---
id: 0260f6fa2a
title: Com-affiliated extortion clusters hijack identities for cloud lateral movement
original_title: The Com’s Identity-Centric Extortion Operations Are Using Cloud-Enabled Lateral Movement
url: https://unit42.paloaltonetworks.com/identity-extortion-cloud-lateral-movement/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-19"
published_at: "2026-12-18T15:00:21.000Z"
authors:
  - Unit 42
comments: null
tags:
  - the-com
  - extortion
  - identity-theft
  - lateral-movement
  - oauth
  - browser-extension
  - research
why_read: >-
  You get two intrusion walkthroughs showing how hijacked identities, stolen OAuth tokens and
  browser extensions carry attackers into cloud data stores.
rank: 6
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Unit 42 tracked a 2026 surge in identity-centric extortion across six criminal activity clusters affiliated with The Com, with victims in financial services, healthcare, high technology, manufacturing, and professional and legal services. In two documented intrusions, attackers hijacked legitimate enterprise identities to move laterally across cloud and SaaS environments and exfiltrate data at scale for multimillion-dollar demands. One intrusion used stolen OAuth tokens and hijacked authenticated sessions; the other used authentication data from a malicious browser extension to move from endpoint to cloud.

A single compromised identity gives attackers trusted permissions and cloud applications, letting them blend into everyday user behaviour and move undetected across on-premises and cloud resources. These crews run extortion-only operations, monetising stolen data without the added detection risk of deploying ransomware. Identity weaknesses featured in 89% of Unit 42's 2025 incident-response cases, and 65% involved identity-based initial access. Unit 42's 2026 data shows both trends continuing.

The clusters share common tradecraft rather than follow a rigid playbook. Techniques include help-desk vishing and IT impersonation, AiTM phishing with SSO and session theft, MFA tampering for session persistence, cloud and SaaS discovery, cross-application privilege expansion, and automated bulk exfiltration. The activity evolved from the original CL-CRI-1116 cluster into multiple offshoots during 2026, drawing on tactics used by groups like Bling Libra. Google Threat Intelligence tracks some of it as UNC6671.

The first case study covers an early-2026 intrusion at a multinational infrastructure services organisation, attributed with moderate confidence to CL-CRI-1116 (BlackFile). The attackers targeted several users, including a high-level executive and later an external contractor account, and misused administrative roles for cloud-native lateral movement.
