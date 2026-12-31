---
id: f846567c4e
title: Claude Desktop cache files show Sift beacon carrying plaintext chat titles
original_title: Claude Sift Beacon Evidence
url: https://github.com/DavidBellamy/claude-sift-beacon-evidence
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-31"
published_at: "2026-12-31T08:50:46.000Z"
authors:
  - jacquesm
comments: https://news.ycombinator.com/item?id=51130170
tags:
  - privacy
  - cname-cloaking
  - claude
  - sift
  - fingerprinting
  - community
why_read: >-
  Raw cache files, SHA-256 checksums and shell commands to verify the Sift beacon payload yourself,
  plus a grep recipe for checking your own Claude Desktop cache.
rank: 7
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A GitHub repository publishes raw Chromium Simple Cache files extracted from macOS Claude Desktop. They show s-cdn.anthropic.com resolving through a CNAME to b-0.hexagon-cdn.com, a Sift Science endpoint. One cached beacon, a 1×1 GIF served from s-cdn.anthropic.com/images/497750.gif, carried the plaintext chat title 'B12 and pins and needles relief - Claude', the chat URL, account and session IDs, and roughly 75 hardware and browser fingerprint parameters. Message body text was not in the beacon.

CNAME cloaking is the mechanism worth noting. The tracker presents as a first-party Anthropic hostname, so domain blocklists keyed to hexagon-cdn.com or sift.com will not match it. The cached s.js script bundles FingerprintJS2 alongside hexagon-analytics.com. Chat titles alone can be sensitive, as the health query here shows, and each beacon tied one to an account UUID. Anthropic lists Sift on its public subprocessor list for fraud and abuse detection, so the arrangement is disclosed, but the payload scope is not obvious from that line.

The evidence is self-published and not independently reviewed. The author says this beacon was chosen for illustration and is not the most sensitive data sent to Sift. Both files embed Sift Science's DigiCert TLS certificate chain, which ties the cloaked hostname to Sift. The repository ships SHA-256 checksums and shell commands to verify the files, plus a grep recipe for inspecting a local Claude Desktop cache under ~/Library/Application Support/Claude/Cache/Cache_Data.
