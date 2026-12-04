---
id: d6227267e0
title: Researchers find US banks sending applicants' Social Security numbers to Reddit and X
original_title: US banks are sharing Social Security numbers with advertising giants Reddit and X
url: >-
  https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/
source: TechCrunch
kind: news
section: security
date: "2026-12-04"
published_at: "2026-12-03T22:10:01.000Z"
authors:
  - Zack Whittaker
comments: null
tags:
  - privacy
  - tracking
  - hashing
  - banking
  - security
  - ftc
  - news
why_read: >-
  The original shows how the researchers tested the traffic and how TechCrunch verified the hash,
  which is useful if you own forms with third-party tags.
rank: 7
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers at security startup Melurna inspected browser network traffic while filling in online account applications at several US banks. They found more than half a dozen sending emails, phone numbers, Social Security numbers and sometimes driver's licence numbers to third parties. Data went out even when the form was never submitted. They told eight banks. Only one removed the code.

Northwest Bank sent this data, plus account and routing numbers, to Reddit during an eight-week acquisition campaign. It has paused the campaign but would not say how many people were affected. CIT Bank, owned by First Citizens, sent data to X and the analytics firm Acoustic. TechCrunch reproduced the CIT finding with a dummy SSN. CIT, X and Acoustic did not respond.

The data was hashed, which Reddit cites as protection. The researchers say that does not help. If the hash matches one already held for an account, the platform can link the banking activity to that user. Numeric inputs such as SSNs are also easy to reverse. The FTC has said hashes are not anonymous.

This is a familiar tracking-pixel failure. Marketing tags on a sensitive form can capture fields by default. The source gives no count of affected people and rests on the researchers' account, plus TechCrunch's single reproduction.
