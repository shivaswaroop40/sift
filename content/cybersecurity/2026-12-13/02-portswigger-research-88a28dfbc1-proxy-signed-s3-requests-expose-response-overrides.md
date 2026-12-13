---
id: 88a28dfbc1
title: Proxy-signed S3 requests expose response overrides for XSS and cache poisoning
original_title: "Pwned as intended: weaponizing documentation at scale"
url: https://portswigger.net/research/pwned-as-intended
source: PortSwigger Research
kind: research
section: vulnerabilities
date: "2026-12-13"
published_at: "2026-12-12T17:00:00.000Z"
authors: []
comments: null
tags:
  - aws-s3
  - cache-poisoning
  - xss
  - response-smuggling
  - akamai
  - ai-agents
  - research
why_read: >-
  The original gives request-level detail for each override attack, the Akamai and Envoy case
  studies, and the open-source tooling behind the scan.
rank: 2
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

PortSwigger researcher Zakhar Fedotkin found that proxies sitting in front of AWS S3 often sign GetObject requests with their own credentials. Attackers can then use response header override parameters such as response-content-type, which AWS restricts to signed requests. A simple scan check found many vulnerable targets, including a banking application where a JavaScript file could be served as HTML and trigger an XSS gadget in an old version of AngularJS.

The impact grows when applications store user-controlled content on cloud storage and proxies blindly sign arbitrary URL parameters. On one file upload target, the overrides forced browsers to render uploaded files as HTML. Varnish excluded the override parameters from its cache key, so the poisoned response was cached and served to other users. Wasabi returns any request header starting with response- as a response header, enabling open redirects and Content-Length and Transfer-Encoding overrides that may permit response smuggling.

The research also claims authentication bypass through Akamai Pragma variable disclosure, platform-wide XSS from chaining EdgeWorkers SSRF with a CSP bypass, full read and write cloud storage access through NetStorage misconfigurations, and DoS and blind XSS through Envoy internal headers. To find such flaws at scale, the author extracted 10,000 headers from GitHub via BigQuery, tested them with Param Miner, and ran an AI agent loop in which a validator subagent re-verified each finding before it became a Burp issue.
