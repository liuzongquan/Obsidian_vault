---
title: "Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38033"
tags: ["GRIP-V", "视频基准", "时序推理"]
---

# Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning

发布GRIP-V程序化视频基准，含100万问题，测试视觉语言模型时序几何与物理推理，最佳模型得分55.6%。

[阅读原文](https://arxiv.org/abs/2611.38033)

## 内容

arXiv:2611.38033v1 Announce Type: cross
Abstract: Robots and other physical-AI systems increasingly rely on vision-language models (VLMs) to perceive a scene and predict how it will evolve. Yet many questions in video benchmarks can be answered from a single frame, so a high score does not show that a model followed the scene over time. We introduce GRIP-V, the video version of GRIP: 40 procedurally generated sub-benchmarks in seven reasoning families, from mechanics and fluids to occlusion, agents, and rule tracking, with 2,500 clips per sub-benchmark and ten questions per clip (1 million questions). Every answer is computed from the simulated scene state and checked by a validator. Questions climb a five-rung ladder from observation through relations, measurement, and multi-step integration to counterfactual reasoning, and 81.1% are flagged as requiring motion because they ask about the trajectory, such as event counts or order, rather than the end state. We evaluated eleven open-weight VLMs on a 100,000-question subset. The best model answers 55.6% of the questions, against a constant-answer baseline of 28.1%. Shown only the final frame, three of five tested models lose 14-15 points of baseline-adjusted accuracy, so they do use motion. Accuracy, however, falls by up to 37 points from the first rung to the last, eight of eleven models are within 6 points of the baseline on counterfactuals, and no model reliably detects injected rule violations. Current VLMs can follow how a scene unfolds, but not yet predict how it would change under an intervention or notice when it breaks the rules, the two abilities a robot needs to plan and to monitor its own actions.
