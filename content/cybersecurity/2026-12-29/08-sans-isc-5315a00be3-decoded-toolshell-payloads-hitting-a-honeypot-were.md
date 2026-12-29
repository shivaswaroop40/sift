---
id: 5315a00be3
title: Decoded ToolShell payloads hitting a honeypot were scans, not takeover attempts
original_title: >-
  Scan or Attack&#x3f; 51 ToolShell Requests Hit My Honeypot &#x5b;Guest Diary&#x5d;, (Tue, Dec
  29th)
url: https://isc.sans.edu/diary/rss/33658
source: SANS ISC
kind: blog
section: threat-research
date: "2026-12-29"
published_at: "2026-12-29T11:22:43.000Z"
authors: []
comments: null
tags:
  - toolshell
  - sharepoint
  - honeypot
  - nuclei
  - deserialization
  - scanning
  - blog
why_read: >-
  The diary shows how to decode ToolShell payloads offline and tell scanner traffic from real
  attacks using headers, gadgets and follow-on behaviour.
rank: 8
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

A DShield web honeypot run by a SANS intern received 519 SharePoint requests on all 32 days from 4 November to 5 December 2026. Fifty-one were ToolShell exploit POSTs to /_layouts/15/ToolPane.aspx from four senders. The POST sets the Referer to SignOut.aspx to bypass authentication, then passes a gzip-compressed .NET object that SharePoint deserializes. The author decoded one payload of each size offline. None dropped a web shell or ran anything destructive. The 1,086-byte variant only tests whether the request parses; the rest prove code ran, then stop.

ToolShell chained an authentication bypass with a code execution bug to take over on-premises SharePoint servers in July 2025, and three of its four CVEs sit in CISA's KEV catalog with known ransomware use. Only on-premises SharePoint Server is affected. Sixteen months on, the traffic persists. The same request shape serves scanners and attackers, so the payload and follow-on behaviour, not the request alone, decide which. Separately, 361 GETs for spinstall0.aspx, the script uploaded in the 2025 attacks, hunt servers someone else already backdoored.

ONYPHE, an internet-wide scanning service, sent 42 of the POSTs, all 1,086 bytes, in bursts two and five days apart while switching /24 networks, which reads as a scheduled job. Sender 220.235.41.138 set an X-Nuclei header naming CVE-2025-53770 and CVE-2025-53771, and its fixed Register tag prefixes match the public Nuclei ToolShell templates. On 15 November it sent 8,388 web requests in 3 hours 37 minutes, 87.9% of that day's traffic, and also probed Struts S2-048 and IBM Data Risk Manager's default SSH account.

Microsoft's guidance for on-premises SharePoint is to run a supported version with the latest security updates, and to turn on AMSI with an antivirus such as Defender, in Full Mode where request body scanning is available. AMSI lets SharePoint hand incoming requests to the antivirus to scan. The diary's remediation list is cut off mid-sentence, so any further steps are not in the source.
