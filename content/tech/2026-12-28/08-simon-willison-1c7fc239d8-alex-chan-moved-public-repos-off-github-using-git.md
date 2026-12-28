---
id: 1c7fc239d8
title: Alex Chan moved public repos off GitHub using Git's dumb protocol
original_title: Publishing Git repos with a static site generator
url: https://simonwillison.net/2026/Dec/27/git-repos-static/
source: Simon Willison
kind: blog
section: infrastructure
date: "2026-12-28"
published_at: "2026-12-27T12:25:25.000Z"
authors: []
comments: null
tags:
  - git
  - static-sites
  - self-hosting
  - github
  - blog
why_read: >-
  The original describes Chan's migration off GitHub and how the dumb protocol serves a repo as
  static files.
rank: 8
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Alex Chan has moved their public projects off GitHub and onto their own static hosting. The mechanism is Git's dumb protocol, which serves a read-only copy of a repository from plain static files over HTTP. A repo can therefore be published the same way as any static site, with no server-side Git process required.

For engineers who want public code on their own domain, this removes the need for a Git daemon or smart HTTP backend. Clones and fetches work against files any web server can deliver. The trade-off is that the protocol is read-only, so pushes and collaboration still need a separate host or workflow. Willison's post is a short link, so the detail sits in Chan's write-up.
