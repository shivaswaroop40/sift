---
id: 8bd2769ce3
title: Response header injection can exfiltrate secrets and turn reflected XSS into stored XSS
original_title: What damage can you do with response header injection?
url: https://portswigger.net/research/response-header-injection
source: PortSwigger Research
kind: research
section: threat-research
date: "2026-12-18"
published_at: "2026-12-17T13:56:31.000Z"
authors: []
comments: null
tags:
  - response-header-injection
  - crlf-injection
  - cache-poisoning
  - session-fixation
  - csp
  - trusted-types
  - research
why_read: >-
  You get tested payloads for each technique, the browser source files behind them, and the caveats
  that make some tricks unreliable.
rank: 2
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

PortSwigger researcher Gareth Heyes demonstrates that response header injection, routinely dismissed as low impact, can silently exfiltrate secrets, poison the browser cache, fix sessions, and achieve XSS through correctly escaped JSON by abusing compression. The techniques target Chrome, Firefox and Safari, and were found by reading browser source for headers with interesting behaviour, then testing each one.

Firefox splits header lines on a bare newline, so filters that only block CRLF fail. A Link header pointing at a data URL injects CSS in Firefox. In Safari, Clear-Site-Data wipes cookies and storage before an injected Set-Cookie lands, enabling session fixation or login CSRF. In Chrome, No-Vary-Search plus a cache lifetime stores one response for every query string, turning reflected XSS into stored XSS that survives a browser restart.

The exfiltration tricks need no XSS at all. A report-only CSP with 'report-sample' sends the first 40 characters of every inline script and event handler to an attacker-controlled Reporting-Endpoints URL. Trusted Types in report-only mode reports the sink name plus the first 40 characters of every string passed to a DOM injection sink, so single-page apps rendering with innerHTML leak names, emails and account numbers.

Some caveats apply. The Firefox newline trick works only over HTTP/1.1, because HTTP/2 and HTTP/3 reject newlines in header values. The Chrome cache poisoning only affects visits that arrive from cross-site top-level navigations, not typed or same-site visits. Heyes could not confirm from Safari's source whether a Set-Cookie in the same response lands before or after the clear, so the reliable fixation uses two responses.
