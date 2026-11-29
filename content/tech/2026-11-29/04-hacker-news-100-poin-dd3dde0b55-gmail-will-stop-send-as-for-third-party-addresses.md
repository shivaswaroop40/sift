---
id: dd3dde0b55
title: >-
  Gmail will stop 'Send as' for third-party addresses in January 2027, breaking Cloudflare routing
  setups
original_title: Gmail "Send as" ends January 2027
url: https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing
source: Hacker News (100+ points)
kind: community
section: industry
date: "2026-11-29"
published_at: "2026-11-28T20:07:37.000Z"
authors:
  - tombakerbuilds
comments: https://news.ycombinator.com/item?id=50681509
tags:
  - gmail
  - cloudflare
  - email
  - dns
  - smtp
  - migration
  - community
why_read: >-
  You get the exact Google wording, a before-and-after table of what breaks, and a cost comparison
  of the four workarounds, useful if you route domain mail into Gmail.
rank: 4
interest_score: 6.3
depth_score: 5
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Google is removing three features for addresses it does not host from January 2027: 'Send as' for third-party addresses in Gmail on web and mobile, Gmailify, and POP fetching from other accounts. Forwarding into Gmail, IMAP access to Gmail, and Send as for Gmail or Workspace identities stay. Existing setups keep working during a transition in late 2026, though new configurations may be restricted.

The author says this breaks the common Cloudflare Email Routing pattern. Routing only forwards mail and hosts no mailbox, so your domain address counts as third-party, even if Send as uses smtp.gmail.com with an app password. Replies from Gmail would go out from your @gmail.com address instead. The mobile app cannot add the address either, because Cloudflare Routing offers no IMAP server.

The post compares four fixes. Send through Cloudflare's SMTP from a desktop app costs $60 a year on Workers Paid. Moving to a mailbox host such as Migadu, iCloud+ or Fastmail means moving MX records away from Cloudflare. Google Workspace costs $84 per user a year. The fourth is an inbox running in your own Cloudflare account.

Treat the comparison with some care. The author runs a product in this space, and the final recommendation is cut off in the text provided. Prices are US list prices checked on 27 November 2026. The Google quotes and the list of what changes look specific and consistent.
