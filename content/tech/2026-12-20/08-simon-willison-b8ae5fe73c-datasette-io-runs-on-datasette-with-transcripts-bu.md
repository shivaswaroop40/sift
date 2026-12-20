---
id: b8ae5fe73c
title: datasette.io runs on Datasette, with transcripts built via MacWhisper and Claude Code
original_title: How datasette.io (and the Datasette advent calendar) are built on top of Datasette (Advent Day 19)
url: https://simonwillison.net/2026/Dec/19/datasette-io/
source: Simon Willison
kind: blog
section: systems
date: "2026-12-20"
published_at: "2026-12-19T23:56:01.000Z"
authors: []
comments: null
tags:
  - datasette
  - baked-data
  - claude-code
  - macwhisper
  - simon-willison
  - blog
why_read: >-
  A worked example of a content site running on Datasette, plus the transcript pipeline and Baked
  Data pattern behind it.
rank: 8
interest_score: 5.7
depth_score: 6
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Simon Willison has posted a behind-the-scenes account of how datasette.io runs on top of Datasette itself. The piece is part of his Datasette Advent 2026 series. It covers how the new Advent calendar works and how the video transcript pages are constructed using MacWhisper and Claude Code. He points readers to his write-up on the Baked Data architectural pattern and to the simonw/datasette.io repository on GitHub.

For anyone who runs Datasette, this is the project using its own tool. The project's site and a dated content feature like an advent calendar are served by the software normally used to publish and explore data. Since the repository is public, the implementation can be read directly rather than inferred from the outside.

The transcript mechanism stands on its own. Video transcript pages are constructed using MacWhisper and Claude Code, which puts AI transcription and an LLM coding agent inside a live publishing workflow rather than a standalone demo. It is a pipeline that other publishers could copy.
