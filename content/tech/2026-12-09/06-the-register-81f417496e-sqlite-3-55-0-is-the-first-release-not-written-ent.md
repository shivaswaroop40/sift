---
id: 81f417496e
title: SQLite 3.55.0 is the first release not written entirely by humans, after a flood of AI bug reports
original_title: SQLite 3.55.0 ends the database's entirely human-written run
url: >-
  https://www.theregister.com/databases/2026/12/08/sqlite-3550-ends-the-databases-entirely-human-written-run/5315367
source: The Register
kind: news
section: languages-and-tools
date: "2026-12-09"
published_at: "2026-12-08T18:15:00.000Z"
authors:
  - Liam Proven
comments: null
tags:
  - sqlite
  - open-source
  - ai-coding
  - maintainers
  - bug-reports
  - databases
  - news
why_read: >-
  You get the maintainer's own account of how AI-generated reports are changing the workload of a
  critical, tiny open source project, and the test-suite figures.
rank: 6
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

SQLite 3.55.0 is the first release of the database that was not entirely human-written. Creator D. Richard Hipp has turned to AI coding assistants, according to an interview on HackerNoon reported by The Register. The release removes the dbdump.c and vtshim.c extensions to stop AI bug scanners targeting them. It adds command-line features and about 10,000 lines of new CLI-script tests.

The cause is volume. Bug and vulnerability reports have risen sharply since October, to dozens a day. Many come from LLM bots misreading the documentation. Even genuine findings are obscure and unlikely to affect real users. Hipp or Dan Kennedy must still triage every one. Hipp says his weekly running has fallen from 30 or 35 miles to about 15.

For anyone depending on SQLite, the signal is about maintainer capacity, not code quality. The project has six committers, of whom roughly three are active, and it accepts no outside pull requests because of its public domain status. Bot reports are an unfunded cost landing on a very small team. Removing code to cut the attack surface is a notable response.

The test figures give context. About 156,000 lines of production C are checked by some 92 million lines of tests, scripts and data. Hipp cautions that much of that is data, not executable test code. The source does not say how the AI-assisted changes were reviewed, so how that safeguard works is unclear.
