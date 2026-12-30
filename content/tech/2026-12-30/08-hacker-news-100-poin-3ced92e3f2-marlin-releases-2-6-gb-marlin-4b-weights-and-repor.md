---
id: 3ced92e3f2
title: Marlin releases 2.6 GB Marlin-4B weights and reports a 66% BF16 six-exam average
original_title: Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s
url: https://github.com/simeronAI/marlin
source: Hacker News (100+ points)
kind: community
section: ai-and-ml
date: "2026-12-30"
published_at: "2026-12-29T15:45:09.000Z"
authors:
  - CostasSarantino
comments: https://news.ycombinator.com/item?id=51105330
tags:
  - llm
  - local-inference
  - quantisation
  - benchmarking
  - pytorch
  - community
why_read: >-
  Inspect the raw benchmark outputs, evaluation settings and launch commands to assess the claims
  and reproduce the local runs.
rank: 8
interest_score: 6.3
depth_score: 5
novelty_score: 8
utility_score: 6
scored: true
model: kimi-k3
---

Simeron Technologies has released Marlin, a PyTorch library and open-weight model family built around recurrent KV memory for looped language models. Its Marlin-4B weights are trained on Qwen3.5-4B and Apache-2.0 licensed. The project reports a 66.0% average across six exams, a 2.6 GB Q4_K_M footprint and 114.9 tokens per second on an Apple M4 Max. It says the approach adds no extra parameters and publishes raw JSON evaluation outputs.

For local inference, the trade-off is a small memory footprint without claiming state-of-the-art accuracy. Marlin-4B’s 66.0% average edges Devstral Small 2 24B’s 65.1%, whose listed 4-bit size is 14.3 GB. It trails Qwen3.5-9B at 68.8%, Gemma 4 E4B at 69.2% and Gemma 4 12B at 78.0%. Its 11.2-second decode estimate also assumes 100 GB/s bandwidth and includes 282.8 hidden plus 149.5 visible generated tokens, so it is not a universal latency measurement.

The evaluation conditions matter. The 66.0% score is BF16 on an H100 with k=8 and B=512; the 2.6 GB size and 114.9-token/s result are Q4_K_M on an M4 Max. Drop-in k=1 BF16 accuracy is 64.8%. On 30-problem M4 Max quantised slices, GPQA Diamond is 43.3%, versus 54.0% BF16. All results are project-reported. The repository includes raw outputs, but no independent replication is provided.
