---
title: "Multi-Head ProbeRM: Rubric-Guided Reward Modeling from Frozen Model Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38668"
tags: ["ProbeRM", "评分维度", "奖励模型"]
---

# Multi-Head ProbeRM: Rubric-Guided Reward Modeling from Frozen Model Representations

提出Multi-Head ProbeRM从冻结表征算五个评分维度，比AutoRubric快17.52-20.65倍。

[阅读原文](https://arxiv.org/abs/2611.38668)

## 内容

arXiv:2611.38668v1 Announce Type: new
Abstract: Reward models play a critical role in aligning large language models (LLMs) with human preferences. However, scalar reward models compress heterogeneous response qualities into one value, making the basis of a judgment difficult to inspect, while rubric-based generative judges make evaluation criteria explicit at the cost of high inference latency. We present Multi-Head ProbeRM, which learns five rubric-aligned dimension scores (Accuracy, Compliance, Clarity, Coverage, and Fidelity) from offline teacher supervision and computes them from one frozen prompt-response encoding. The rubric defines the scoring targets during training. Inference requires only the prompt and response, with no separate evaluation prompts, rubric generation, or teacher-model calls. We LoRA-adapt Qwen3 as a scalar reward model, freeze the backbone, train five bounded linear probes on teacher-annotated scores across 9,400 preference pairs, and rank responses by the arithmetic mean of the five outputs. Across RewardBench 2, JudgeBench, RM-Bench, and xf-edu-preference, Qwen3-4B achieves 68.19%, 61.45%, 72.96%, and 61.50%, for a four-benchmark mean of 66.02%. Qwen3-8B achieves 69.51%, 65.32%, 73.00%, and 64.40%, for a mean of 68.06%. On xf-edu-preference, both models exceed the strongest evaluated 4B-8B scalar and generative baselines at 56.50% and 54.40%. In a matched timing study, ProbeRM is 4.48x and 4.23x faster than OpenRubric on the 1,000-pair xf-edu-preference test set, and it scores the full four-benchmark suite in 1,351.23 s and 1,997.19 s at 4B and 8B, 17.52x and 20.65x faster than AutoRubric. These results show that a shared representation can deliver rubric-aligned dimension feedback and accurate preference ranking with efficient scoring.
