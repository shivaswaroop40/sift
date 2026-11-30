---
id: 956cad27a1
title: MadApe phishing kit takes Microsoft 365 access through device code flow, with no password
original_title: MadApe phishing kit steals Microsoft 365 access without ever asking for a password
url: https://www.helpnetsecurity.com/2026/11/30/madape-phishing-kit-microsoft-365-device-code/
source: Help Net Security
kind: news
section: threat-research
date: "2026-11-30"
published_at: "2026-11-30T09:52:24.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - phishing
  - device-code
  - microsoft-365
  - group-ib
  - conditional-access
  - mfa-bypass
  - news
why_read: >-
  The original has the full lure chain, the infrastructure figures and the published YARA rules and
  indicators you can use for detection.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Group-IB has described MadApe, a previously undocumented phishing kit that gets into Microsoft 365 accounts without collecting a password. It abuses Microsoft's Device Code authentication. Victims receive a PDF lure, pass a CAPTCHA-style check, and are shown a device code to paste at microsoft.com/devicelogin. The kit's backend polls Microsoft's token endpoint and collects the access token, and a refresh token where supported.

Sign-in happens on a legitimate Microsoft domain, so there is no fake login page to flag. Group-IB says a successful authentication of this kind may also satisfy MFA requirements. The tokens open a path to the victim's mailbox and files. The random verification challenge is meant to keep security scanners away from the next stage.

The templates imitate SharePoint, OneDrive, Teams, Adobe Acrobat and DocuSign, in at least nine languages. Group-IB mapped 155 root domains, with the kit deployed on 97 of them. Most were registered between mid-June and late August 2026, 86.4% through Dynadot. Nine legitimate sites hosting redirects were likely compromised. The earliest operator panel seen was on 19 August 2026.

Group-IB did not attribute the campaign to a known actor. It linked the infrastructure through weak signals that recur together, such as registrar, naming, templates and kit code. It has published YARA rules and indicators of compromise. Its advice is to block the Device Code flow with Conditional Access where it is not needed.
