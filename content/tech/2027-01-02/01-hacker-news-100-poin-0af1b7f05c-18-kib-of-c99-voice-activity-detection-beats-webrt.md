---
id: 0af1b7f05c
title: 18 KiB of C99 voice activity detection beats WebRTC and TEN VAD, rivals Silero v5
original_title: Detecting speech without AI in just 18 KiB of C
url: https://arxiv.org/abs/2612.49265
source: Hacker News (100+ points)
kind: community
section: papers
date: "2027-01-02"
published_at: "2027-01-01T20:54:03.000Z"
authors:
  - freelaptops
comments: https://news.ycombinator.com/item?id=51152038
tags:
  - voice-activity-detection
  - audio
  - signal-processing
  - c99
  - edge-deployment
  - community
why_read: >-
  You get the full method, the ablations behind each design choice, and the numbers showing where
  neural VADs still win.
rank: 1
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

An arXiv paper presents code-vad, a 16 kHz streaming voice activity detector in 1,532 lines of standalone C99 with no neural network, runtime, or per-frame heap allocation. The stripped library is 17.9 KiB, 0.79% of Silero v5's 2.22 MiB ONNX weights, and runs 801x real-time on one core. On a frozen dev split it reaches 0.0777 false alarm at 5% miss, against 0.2508 for TEN VAD and 0.5624 for WebRTC mode 1, and is competitive with Silero v5 on ROC-AUC (0.9764 versus 0.9684).

Voice activity detection sits in the hot path of conferencing, transcription, and always-on audio. The usual options force a trade. Silero v5 needs 2.22 MiB of ONNX weights and an inference runtime. WebRTC VAD is 2.8 times larger than code-vad and, on these dev numbers, far less accurate. A dependency-free C file changes the maths for edge and embedded targets. It also gates speech faster, with 70/60 ms onset and offset lag against Silero's 90/100 ms.

The learned state is deliberately tiny. All of it reduces to 857 closed-form Gaussian parameters in 1.29 KiB, arranged as a 13-class regularized QDA scorer in an 8D Fisher subspace, with whitened pitch-motion, an 8-harmonic phase-vocoder, and minimum-statistics noise cues inside a two-state HMM. The authors use 2,244-clip ablations to explain streaming VAD through acoustic invariances and fast/slow timescale decoupling, and causally debug a clean-voice failure from 15.3% to 100%.

The results carry caveats. The sealed holdout is pending, dev-set selection exposure is disclosed, and the baselines were untuned. Neural models still lead on real-world AUC (0.902 versus 0.850) and babble noise (0.779 versus 0.724), so the advantage does not yet extend beyond the dev distribution.
