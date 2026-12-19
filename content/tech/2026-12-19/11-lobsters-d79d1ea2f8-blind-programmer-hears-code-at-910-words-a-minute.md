---
id: d79d1ea2f8
title: Blind programmer hears code at 910 words a minute and pictures it in braille
original_title: What code looks like when you're blind
url: https://quin.fyi/posts/what-code-looks-like.html
source: Lobsters
kind: community
section: culture
date: "2026-12-19"
published_at: "2026-12-18T23:15:58.000Z"
authors:
  - quin.fyi by Quin
  - quin.fyi by Quin
comments: https://lobste.rs/s/tqjdmp/what_code_looks_like_when_you_re_blind
tags:
  - accessibility
  - screen-readers
  - braille
  - nvda
  - developer-tooling
  - community
why_read: >-
  You get the author's exact screen reader configuration and reasoning, plus a recording of code
  read aloud at two speech rates.
rank: 11
interest_score: 5.7
depth_score: 6
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

A completely blind programmer has written a first-person account of how they read and write code. The setup is Notepad2 and a command prompt. On Windows they run NVDA with the Eloquence synthesizer at roughly 910 words per minute. NVDA's punctuation level is set to "some", with one concession to programming: it reads braces aloud. Indentation is conveyed by a tone whose pitch rises with each level of nesting.

The detail matters for anyone building editor or screen reader tooling. Hearing "left paren right paren" on every method call is noise at that speech rate, so the author relies on context and arrows through characters only to verify what was actually typed. The indentation tone plays while the line is spoken, a timing choice that keeps the audio intelligible. These are concrete design constraints, not abstract accessibility principles.

When the author pictures code, it appears in six-dot braille that mixes three codes. Numbers and operators come from Nemeth, brackets from Unified English Braille, and the rest from English Braille American Edition. They never consciously translate, comparing it to a sighted programmer not choosing a font to think in. Eight-dot computer braille offers a one-to-one ASCII mapping, but they learned six-dot as a child and never switched. They also maintain MathBridge, a library translating maths into Nemeth and UEB, with several hundred test cases.
