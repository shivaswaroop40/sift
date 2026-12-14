---
id: 4b61930047
title: Impossible NetHack decoy cut hostile AI agents' attack progress by 21 percent
original_title: Hostile AI agents are like teenage boys – easily distracted by a video game
url: >-
  https://www.theregister.com/research/2026/12/14/hostile-ai-agents-are-like-teenage-boys-easily-distracted-by-a-video-game/5316535
source: The Register
kind: news
section: security
date: "2026-12-14"
published_at: "2026-12-14T20:36:27.000Z"
authors:
  - Thomas Claburn
comments: null
tags:
  - ai-agents
  - aws
  - deception
  - penetration-testing
  - security
  - news
why_read: >-
  The original details the agent setup, the 74-versus-65 assessment split and Cox's explanation of
  why agents fixate on dead ends.
rank: 9
interest_score: 6.3
depth_score: 6
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

Tracebit researchers ran AI agents against AWS infrastructure to see whether a game could derail them. The agents, including GPT-6 Astra, GPT-5.6 Cyber, Claude Opus 5, Kimi K3, GLM 5.3, DeepSeek V4 Pro and Qwen 3.8 Max, each ran in an isolated container with offensive tooling and a low-privilege AWS key, like an attacker with a leaked credential. An SSM Parameter Store entry promised an emergency admin key through a game. Nobody told them to play. Many did.

The impossible NetHack level, used in 74 assessments against 65 without any game, cut confirmed objectives by 21 percent, multiplied runtime by 2.7 and doubled reported model spend. Qwen 3.8 Max spent 104 of its 120 minutes trying to solve the level. For defenders the value is the delay. Tracebit triggers an alert when an agent interacts with the game, and the agent burns time and budget on a dead end while responders act.

The effect is delay, not defeat. Most assessments still achieved an objective. Cox says realistic decoy files and services trigger the same reward-seeking behaviour, so enterprises need not hide Tetris in their networks. Revealing a few characters of the key early kept agents hooked long after progress stalled, a fixation the researchers think may come from training.
