---
id: b1da61bac8
title: Datasette Agent gains sandboxed code execution via Fly Sprites plugin
original_title: Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)
url: https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/
source: Simon Willison
kind: blog
section: languages-and-tools
date: "2026-12-16"
published_at: "2026-12-15T23:54:07.000Z"
authors: []
comments: null
tags:
  - sandboxing
  - datasette
  - fly-io
  - datasette-agent
  - code-execution
  - blog
why_read: >-
  You get Willison's video demo of the new plugin and his first look at Sprites 2.0 as a sandbox for
  agent code execution.
rank: 10
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Fly.io released Sprites 2.0, the upgraded version of its sandboxing product. Simon Willison has built datasette-agent-sandbox-sprites, a plugin demonstrated in a video posted the same day. It is the first backend for his planned general datasette-agent-sandbox abstraction. The aim is sandboxed code execution inside Datasette Agent, for importing arbitrary data and running cleanup operations that SQL queries alone cannot express.

For anyone building agent tools that must run generated or untrusted code, the pattern is worth watching. Datasette Agent's operations were limited to what SQL can express. A sandbox backend moves data import and cleanup into executable code while keeping it isolated from the host. Because the plugin sits under a general abstraction, further backends could follow without changes to the agent itself.

The post is brief and points to a video demo. It carries no performance figures, pricing or security details for Sprites 2.0. Willison discloses that Fly.io sponsored his work in the past, and states he was not compensated for this video and does not do sponsored content.
