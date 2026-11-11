---
title: "Third Eye: Beyond Immediate Gains in Recursive Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12988"
tags: ["Third Eye", "递归自我改进", "持续更新"]
---

# Third Eye: Beyond Immediate Gains in Recursive Self-Improvement

提出Third Eye区分即时收益与再次更新后的结果，发现后续更新使自更新效用下降约1.78个百分点。

[阅读原文](https://arxiv.org/abs/2611.12988)

## 内容

arXiv:2611.12988v1 Announce Type: cross
Abstract: Does a useful self-update remain useful after the model updates again? Third Eye separates immediate performance from the outcome of a further native update. We evaluate five 3-8B backbones on math and code: 64 fresh runs, three candidates per run, and three continuations per candidate. Selection and final scoring use disjoint items. In the balanced Qwen3-4B/Llama-3.2-3B comparison, immediate-selected utility is near zero, but continuation reduces it by 1.78 percentage points (simultaneous 95% interval [0.68, 2.88]). Candidate-averaged immediate utility is already negative: selection partly accounts for the apparently neutral first step. Continuation also lowers utility for SmolLM3-3B and Llama-3.1-8B; Qwen3-8B remains inconclusive. Target and out-of-distribution losses dominate retention changes. Matched recipe and recipient-donor controls identify neither a reliable mitigation nor a single mechanism. The results support evaluating persistent self-updates as adaptation transitions, with independent scoring and a no-update baseline, rather than interpreting immediate performance as their full value.
