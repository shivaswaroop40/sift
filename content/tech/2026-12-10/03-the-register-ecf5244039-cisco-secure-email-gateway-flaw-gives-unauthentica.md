---
id: ecf5244039
title: Cisco Secure Email Gateway flaw gives unauthenticated root and is being exploited
original_title: Cisco Secure Email Gateway remote code execution vuln under active exploit, says CISA
url: >-
  https://www.theregister.com/patches/2026/12/10/cisco-secure-email-gateway-remote-code-execution-vuln-under-active-exploit-says-cisa/5315861
source: The Register
kind: news
section: security
date: "2026-12-10"
published_at: "2026-12-10T17:10:00.000Z"
authors:
  - Brandon Vigliarolo
comments: null
tags:
  - cisco
  - cve
  - email-security
  - rce
  - cisa
  - patching
  - news
why_read: >-
  The original gives the exact engine version cutoff, the CLI check and the log search, which you
  can run against your appliances today.
rank: 3
interest_score: 7.7
depth_score: 6
novelty_score: 9
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Cisco has warned that attackers are exploiting CVE-2026-131530, a flaw in the anti-spam engine of AsyncOS for Secure Email Gateway. Crafted emails with code hidden in SMTP headers can lead to commands running as root, with no authentication. Any virtual, physical or cloud SEG running an anti-spam engine earlier than 3.13.3-118 is affected, whatever its configuration.

Cisco says there is no workaround, but a fix exists and can be applied without restarting the appliance. Admins can check the engine version with antispamstatus from the CLI, and can grep system_logs for messages containing "System Security". Cisco has already contacted cloud customers whose instances may have been compromised.

The absence of that log message proves little. Cisco admits that root access lets attackers remove or hide evidence of exploitation. Cisco found the flaw in internal scanning, and has not said when attackers began using it.

The CVE record gives a CVSS score of 6.5, which is medium. Cisco still rates the advisory Critical, because the impact comes from a chain of weaknesses that are each rated at most Medium. The advisory does not describe the chain.
