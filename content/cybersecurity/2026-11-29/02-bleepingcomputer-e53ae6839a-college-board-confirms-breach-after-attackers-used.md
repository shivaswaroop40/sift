---
id: e53ae6839a
title: College Board confirms breach after attackers used AI tools to find a signup page flaw
original_title: College Board confirms data breach after unauthorized password changes
url: >-
  https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/
source: BleepingComputer
kind: news
section: incidents
date: "2026-11-29"
published_at: "2026-11-28T17:45:59.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - data-breach
  - college-board
  - account-takeover
  - ai-assisted-attacks
  - third-party-risk
  - password-reset
  - news
why_read: >-
  Read the original for the incident timeline, College Board's response steps and the student
  reports, which show how the account takeover played out during a holiday support closure.
rank: 2
interest_score: 5.3
depth_score: 4
novelty_score: 7
utility_score: 5
scored: true
model: claude-sonnet-5-5
---

College Board says attackers exploited a vulnerability in the signup page for professional accounts. The company told BleepingComputer they found it using AI-powered tools. The access let them start password resets for some users and read basic registration data such as names and email addresses. Students reported unexpected password changes on Thanksgiving, all appearing to come from North Bergen, New Jersey.

The attackers also reached systems used to submit CSS Profile financial aid applications. A third-party vendor that stores submitted financial aid data had a separate breach at the same time, which College Board believes is linked. It is still working out what was taken. CSS Profile and IDOC hold Social Security numbers, income, assets and tax documents. Test scores and exam questions were not accessed, it says.

The AI claim comes from a preliminary assessment and is not independently verified. For defenders, the case shows a public registration flow acting as the way into account takeover, with a linked vendor breach widening the exposure. Password reset flows and third-party data stores both need monitoring and tight controls.

College Board has paused new registrations and CSS Profile access, and plans further password resets, including for SAT proctors ahead of the 5 December exam. It has not said how many accounts are affected. No group has claimed the attack, and financial aid deadlines as early as 1 December add pressure on families.
