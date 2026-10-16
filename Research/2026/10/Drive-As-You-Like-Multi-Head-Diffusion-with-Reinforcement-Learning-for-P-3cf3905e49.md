---
title: "Drive As You Like: Multi-Head Diffusion with Reinforcement Learning for Personalized Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.16947"
tags: ["M-Diffusion", "个性化驾驶", "nuPlan"]
---

# Drive As You Like: Multi-Head Diffusion with Reinforcement Learning for Personalized Driving

提出双解耦多头部扩散规划器，用LLM推断驾驶意图，在nuPlan上实现策略对齐且规划性能有竞争力。

[阅读原文](https://arxiv.org/abs/2508.16947)

## 内容

arXiv:2508.16947v3 Announce Type: replace-cross
Abstract: Personalized autonomous driving requires understanding the driving needs implicit in user requests. This is challenging when driving demonstrations lack style annotations and behavioral adaptation risks degrading planning quality. We propose M-Diffusion Planner with a dual-decoupling design: separating intent understanding from trajectory planning, and general planning capability learning from strategy alignment. A large language model infers driving needs and selects a strategy, which is executed by the corresponding head of a shared diffusion planner. Following imitation pretraining, strategy-specific rewards specialize individual heads without style annotations. We innovatively adapt Group Relative Policy Optimization using surrogate policy-ratio estimation and constrained head-specific updates to mitigate degradation of pretrained planning capabilities. Open-loop and closed-loop evaluations on nuPlan demonstrate distinct strategy-aligned behaviors and competitive planning performance. Further experiments assess intent-to-strategy mapping and collision risk, and analyze the effects of reward design and optimization on strategy alignment and planning quality.
