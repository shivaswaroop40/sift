---
id: "6806109194"
title: Researcher finds bypasses and bugs in HTML sanitizers, including AntiSamy, Symfony and Loofah
original_title: HyperText Mischief Language
url: https://portswigger.net/research/hypertext-mischief-language
source: PortSwigger Research
kind: research
section: vulnerabilities
date: "2026-12-03"
published_at: "2026-12-02T14:30:00.000Z"
authors: []
comments: null
tags:
  - html-sanitizers
  - dom-clobbering
  - antisamy
  - xss
  - portswigger-research
  - parser-differentials
  - research
why_read: >-
  The post has working payloads and the parser reasoning behind each bypass, which helps when
  testing your own sanitizer configuration or choosing a library.
rank: 2
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Gareth Heyes of PortSwigger Research tested fifteen popular HTML sanitizers, including DOMPurify, jsoup, Bleach and ammonia. Several libraries had flaws. Symfony html-sanitizer, AntiSamy and Loofah allowed the name attribute on img and form, which permits DOM clobbering of functions such as document.getElementById. HTMLSanitizer allowed the for attribute on labels, so untrusted content can click buttons elsewhere on the host page.

Three libraries mishandled oversized numeric entities: OWASP java-html-sanitizer, AntiSamy and mganss/HtmlSanitizer. A hex value too large for the stored integer wraps, so &#x10000000000000061; becomes the letter a, while browsers produce a replacement character. The sanitizer and browser then disagree about the input. A slightly larger value wraps to -1 and makes AntiSamy abort the whole scan with an exception.

AntiSamy also serialises an empty textarea as a self-closing tag, which browsers ignore. The textarea then swallows following markup until a closing tag, so a harmless-looking img title can end it and introduce an onerror handler. A separate AntiSamy bug needs the non-default preserveComments setting. There, its NekoHTML parser handles a conditional comment so that the output ends up executable. The source text is truncated before the end of that explanation.
