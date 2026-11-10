---
title: "Stabilizing Policy Optimization via Logits Convexity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00963"
tags: ["LCO", "策略优化", "logits凸性"]
---

# Stabilizing Policy Optimization via Logits Convexity

从梯度角度分析SFT与RL稳定性差异，提出Logits Convex Optimization框架使策略对齐目标分布，在多模型家族上提升RL稳定性。

[阅读原文](https://arxiv.org/abs/2603.00963)

## 内容

arXiv:2603.00963v3 Announce Type: replace-cross
Abstract: While reinforcement learning (RL) has been central to the recent success of large language models (LLMs), RL optimization is notoriously unstable, especially when compared to supervised fine-tuning (SFT). In this work, we investigate the stability gap between SFT and RL from a gradient-based perspective, and show that the convexity of the SFT loss with respect to model logits plays a key role in enabling stable training. Our theoretical analysis demonstrates that this property induces favorable gradient directionality during optimization. In contrast, Proximal Policy Optimization (PPO), a widely adopted policy gradient algorithm utilizing a clipped surrogate objective, lacks this stabilizing property. Motivated by this observation, we propose Logits Convex Optimization (LCO), a simple yet effective policy optimization framework that aligns the learned policy with an optimal target derived from the original RL objective, thereby emulating the stabilizing effects of logits-level convexity. Extensive experiments across multiple model families show that our LCO framework consistently improves training stability and outperforms conventional RL methods on a broad range of benchmarks.
