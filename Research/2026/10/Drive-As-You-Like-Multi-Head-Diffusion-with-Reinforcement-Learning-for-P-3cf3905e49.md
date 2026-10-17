---
title: "Drive As You Like: Multi-Head Diffusion with Reinforcement Learning for Personalized Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.16947"
tags: ["个性化驾驶", "扩散规划器", "GRPO"]
---

# Drive As You Like: Multi-Head Diffusion with Reinforcement Learning for Personalized Driving

LLM推断驾驶需求并选策略，由共享扩散规划器对应头执行，配合改进GRPO微调，nuPlan上呈现策略对齐行为。

[阅读原文](https://arxiv.org/abs/2508.16947)

## 内容

arXiv:2508.16947v3 Announce Type: replace-cross
Abstract: Personalized autonomous driving requires understanding the driving needs implicit in user requests. This is challenging when driving demonstrations lack style annotations and behavioral adaptation risks degrading planning quality. We propose M-Diffusion Planner with a dual-decoupling design: separating intent understanding from trajectory planning, and general planning capability learning from strategy alignment. A large language model infers driving needs and selects a strategy, which is executed by the corresponding head of a shared diffusion planner. Following imitation pretraining, strategy-specific rewards specialize individual heads without style annotations. We innovatively adapt Group Relative Policy Optimization using surrogate policy-ratio estimation and constrained head-specific updates to mitigate degradation of pretrained planning capabilities. Open-loop and closed-loop evaluations on nuPlan demonstrate distinct strategy-aligned behaviors and competitive planning performance. Further experiments assess intent-to-strategy mapping and collision risk, and analyze the effects of reward design and optimization on strategy alignment and planning quality.
