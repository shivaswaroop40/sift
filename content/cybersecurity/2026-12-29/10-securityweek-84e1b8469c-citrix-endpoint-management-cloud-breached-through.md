---
id: 84e1b8469c
title: Citrix Endpoint Management cloud breached through known Apache Axis RCE flaw
original_title: Citrix Cloud Service Hacked via Known Apache Vulnerability
url: https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/
source: SecurityWeek
kind: news
section: cloud-and-supply-chain
date: "2026-12-29"
published_at: "2026-12-29T10:50:00.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - citrix
  - data-breach
  - apache-axis
  - cve-2026-90436
  - xenmobile
  - kev
  - news
why_read: >-
  The original details the exposed data types, the secrets Citrix wants rotated, and the patch
  guidance for XenMobile Server.
rank: 10
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Citrix has disclosed that an attacker exploited a known Apache flaw to breach its Citrix Endpoint Management (CEM) cloud service. The intrusion happened on December 24, when the attacker compromised a CEM server and then reached customer databases, backups, and service credentials. The flaw, CVE-2026-90436, allows unauthenticated remote code execution against products using the discontinued Apache Axis 1.x technology.

Citrix is treating every credential and key stored in the service for an affected customer as exposed, including values that were encrypted. It has advised all CEM cloud customers to replace certificates, API keys, Active Directory and Microsoft Entra ID credentials, and VPN and Wi-Fi passwords. Potentially compromised data also includes names, email addresses, phone numbers, device location histories, and directory and gateway configuration data.

The flaw was disclosed on November 6 and added to CISA's KEV catalog on November 18. Previous exploitation has been reported in attacks against Atlassian Confluence Data Center and N-able N-central. The December 24 intrusion therefore came more than a month after the flaw was listed as known to be exploited.

Citrix has migrated CEM cloud customers to new infrastructure and removed the vulnerable component. It has also released security updates for XenMobile Server, the on-premises version, and warned that exploits against unmitigated instances have been observed. Self-hosted deployments were not part of the cloud breach. Citrix has not said how many customers are affected, has not attributed the attack, and found no evidence of access to its other products.
