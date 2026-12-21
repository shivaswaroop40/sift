---
id: d6082788d4
title: GPUScope lets one browser tab identify sites open in another
original_title: Your browser tabs can spy on each other through the GPU
url: https://www.helpnetsecurity.com/2026/12/21/research-gpu-side-channel-attack/
source: Help Net Security
kind: news
section: papers
date: "2026-12-21"
published_at: "2026-12-21T06:00:02.000Z"
authors:
  - Mirko Zorz
comments: null
tags:
  - gpu
  - side-channel
  - browser-security
  - timing-attack
  - privacy
  - news
why_read: >-
  You will get the attack's accuracy figures, its cross-browser reach, and why current browser
  mitigations do not stop it.
rank: 4
interest_score: 6.7
depth_score: 7
novelty_score: 8
utility_score: 5
scored: true
model: glm-5.3
---

Researchers at Ruhr University Bochum and the Max Planck Institute for Security and Privacy have built GPUScope, a JavaScript attack that infers which site or video a victim has open in another browser tab. It works in Chrome, Safari, and Firefox. Google, Mozilla, and Apple acknowledged the risk but have deferred a fix in favour of other vulnerabilities, so users remain exposed.

The attack breaks the assumption that one tab cannot see what another is doing. All tabs queue drawing work on the same GPU, and GPUScope times tiny jobs it drops into that queue to read the delay patterns other tabs create. A VPN offers no protection because the leak happens on the device, and in one test a probe in Firefox identified sites open in Chrome.

Given 100 popular websites, GPUScope named the open one about nine times in ten after a few seconds. Recognising a popular YouTube music video took around half a minute, and results varied between machines. Extra tabs cut accuracy sharply, though it still beat random guessing. Delivery needs only a malicious ad or a compromised third-party script, and the attacker must train the model on a machine like the victim's.

Current mitigations fall short. The clock blurring introduced after Spectre does not stop it, and Tor Browser's coarser clock, which blunted the attack in simulations, breaks sites that need accurate timing. The probe is not stealthy and sends GPU jobs far more often than normal pages, but no browser checks for that. The team proposes a submission cap with a permission prompt and plans to publish the attack code. Until browsers change, reviewing ads and third-party scripts is the practical defence.
