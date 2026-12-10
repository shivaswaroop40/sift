---
id: 58baab04cb
title: Trail of Bits reports unpatched code execution flaws in orjson and ships a temporary fork
original_title: Unpatched Critical Vulnerabilities in Orjson
url: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-10"
published_at: "2026-12-10T12:32:16.000Z"
authors:
  - ingve
comments: https://news.ycombinator.com/item?id=50837317
tags:
  - orjson
  - python
  - vulnerability
  - supply-chain
  - json
  - trail-of-bits
  - community
why_read: >-
  The original has the exploit code, affected version ranges, migration commands and a method for
  finding orjson in transitive dependencies.
rank: 5
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Trail of Bits and OpenAI independently found vulnerabilities in orjson, the Python JSON library. One allows arbitrary code execution when serialising untrusted data. Another lets attackers alter what an application reads when parsing JSON. Both teams say they demonstrated code execution. There is no patched upstream release. Affected versions include 3.13.0, all of 3.12.x and 3.11.x, and back to at least 3.10.6.

The maintainer did not fix the issues despite outreach from Trail of Bits starting 6 August 2026, plus attempts by OpenAI, CERT and the Python Software Foundation's Seth Larson. Only one reply reached Larson. Two further releases shipped without fixes. Trail of Bits cites about 3,000 direct and 17,000 indirect dependents, and around eight million downloads a day.

The OpenAI finding is a cache-poisoning flaw. A weak hash in orjson's key cache lets an attacker force collisions and overwrites. The post's examples show a forged admin JWT claim and a later request's key being deserialised as "admin". The cache persists across calls, so one request can affect others.

The advice is to move to the standard json module or pydantic_core, accepting a performance cost. orjson is roughly ten times faster than json and supports NumPy types. Trail of Bits offers meteorjson, an API-compatible fork with only security fixes, which it will maintain until 31 May 2027. Do not downgrade, as older versions may be affected.
