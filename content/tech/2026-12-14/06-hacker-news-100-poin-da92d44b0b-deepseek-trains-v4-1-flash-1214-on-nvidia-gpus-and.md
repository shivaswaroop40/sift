---
id: da92d44b0b
title: DeepSeek trains V4.1 Flash 1214 on Nvidia GPUs and Ascend 950DT
original_title: DeepSeek-v4.1-Flash-1214
url: https://api-docs.deepseek.com/zh-cn/updates/
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-14"
published_at: "2026-12-14T12:40:17.000Z"
authors:
  - dares2573
comments: https://news.ycombinator.com/item?id=50889013
tags:
  - deepseek
  - llm
  - ascend
  - computer-use
  - agents
  - benchmarks
  - community
why_read: >-
  The original changelog, in Chinese, lists every benchmark score with its evaluation conditions and
  links the computer-use setup guides.
rank: 6
interest_score: 6.7
depth_score: 5
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

DeepSeek has shipped DeepSeek-V4.1-Flash-1214, an update to its Flash model trained jointly on Nvidia GPUs and the Ascend 950DT. The web app, mobile app and API all now serve the new model, with the API name deepseek-flash and pricing unchanged. Reported scores against the previous 1017 build include 61.1 on Terminal Bench 4.1, 83.3 on OSWorld V2.1, and 65.7 on THU-ResearchMath.

The mixed Nvidia and Ascend training is the detail worth noting. A major lab is now producing a production model partly on domestic Chinese accelerators, which matters to anyone pricing GPU capacity or tracking supply chains. The latency claim is also concrete. At roughly the same total output length as the 1017 build, the model issues tool calls in parallel, cutting the number and wait time of tool round-trips and shortening end-to-end agent tasks.

The benchmark numbers carry caveats. Coding agent scores were measured through the Claude Code framework, not DeepSeek's own harness. The OSWorld 83.3 comes from the official offline subset of 82 questions, chosen to stop the model retrieving answers from the web. THU-ResearchMath is a private set of 65 research-level maths problems from Tsinghua, so the score cannot be independently reproduced. SWE-sweep sits at 13.1.

The release also emphasises computer use. The model can operate a computer in the background, reading the screen and completing long-horizon tasks once granted permissions. The capability is callable from DeepSeek Harness, Codex, Claude Code and OpenCode, and adapts to the DSH CUA, Trycua and Codex CUA backends. DeepSeek also claims better from-scratch project building, including 3D modelling and video scene reconstruction.
