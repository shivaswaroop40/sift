---
id: 531378bf3a
title: Citrix cloud breach exposed device management credentials via known Apache Axis flaw
original_title: Citrix says breach exposed customers’ device management credentials
url: https://therecord.media/citrix-cyberattack-breach-cloud
source: The Record
kind: news
section: incidents
date: "2026-12-30"
published_at: "2026-12-29T13:30:00.000Z"
authors: []
comments: null
tags:
  - citrix
  - data-breach
  - apache-axis
  - cve-2026-90436
  - mdm
  - credentials
  - news
why_read: >-
  The original sets out the full range of exposed data, Citrix's remediation checklist, and the
  unanswered questions about the intrusion timeline.
rank: 6
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

Citrix has disclosed that an attacker broke into its Citrix Endpoint Management cloud service on December 24 and stole customer data. The attacker exploited CVE-2026-90436 in Apache Axis 1.4, an obsolete and unmaintained component. CISA had added the bug to its Known Exploited Vulnerabilities catalog on November 18, more than a month before the breach. The attacker took control of one server, then reached customer databases and backups.

Citrix is treating every credential and key stored in the service for an affected customer as exposed. Stolen data ranged from staff names, email addresses and mobile numbers to device location histories, credentials, tokens, certificates and keys. Enlyft estimates roughly 1,700 organisations use Citrix device-management software, including hospitals, banks, insurers and government bodies. Citrix has not identified affected customers or given a total count.

Citrix advises all CEM cloud customers, notified or not, to replace API keys, tokens and certificates, reset directory credentials, change Wi-Fi and VPN passwords, and check for unusual activity since December 24. It also urged customers to warn staff about phishing that uses the stolen personal data. On-premises XenMobile Server customers were not affected by the cloud breach, but Citrix says the same bug has been exploited against unpatched XenMobile servers.

Citrix has not said when it first learned its cloud service was vulnerable or when it discovered the intrusion, and has not attributed the attack or said whether stolen credentials have been used. It found no evidence that other products were accessed, and has rebuilt the service and removed the vulnerable component. Customers must assess their own notification duties; EU and UK law generally requires regulator notice within 72 hours of a reportable breach.
