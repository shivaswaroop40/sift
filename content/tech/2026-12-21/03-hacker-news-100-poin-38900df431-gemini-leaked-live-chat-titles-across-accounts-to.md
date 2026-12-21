---
id: 38900df431
title: Gemini leaked live chat titles across accounts to signed-out browsers
original_title: I got a live feed of everyone's Gemini chat titles
url: https://paul.koeck.dev/writeups/gemini-chat-titles
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-21"
published_at: "2026-12-20T19:52:05.000Z"
authors:
  - sdko
comments: https://news.ycombinator.com/item?id=50980867
tags:
  - gemini
  - google
  - security
  - idor
  - access-control
  - event-streaming
  - community
why_read: >-
  You get the Punctual watch mechanism, decoded event JSON, and before-and-after traces of the leak
  and fix.
rank: 3
interest_score: 6.7
depth_score: 7
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

A researcher found that Gemini's live task-update feed would stream other users' chat titles to anyone. The feed runs on a Google service called Punctual, which pushes change events to the browser over a WebChannel. A four-request proof of concept, run fully signed out with no cookies or OAuth token, registered a watch without the account filter and received chat IDs and titles across accounts. The session token and channel ID from the setup requests only proved client continuity, not identity.

The title is the sensitive part. Gemini generates it from the prompt, and it sat in objectPath.parts[2].string while the task was still in_progress. Punctual does check ownership, but per-user notifications were marked is_public, and the user ID in the path did not make them private. The lesson for change-notification services is that path components do matching, not authorisation. Each event also carried change timestamps, versions, and Spanner commit and tailer timings.

The controls ruled out an echo of the request. Signed out, private objects were rejected with UNAUTHENTICATED. A mistyped topic and a made-up user ID were both accepted but returned nothing. Only the real Gemini feed returned data. The author counted incoming events with a script and did not read anyone's titles or open their chats.

After the fix, the watch subscription still opened during the retest, but no conversation events arrived. The author had flagged earlier that watch registration and the channel read are separate requests, and that distinction is what made the retest informative. As far as the retest shows, the fix stops the events rather than rejecting the watch itself.
