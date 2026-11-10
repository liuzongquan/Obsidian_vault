---
title: "JoMoHa: Joint Model--Harness Optimization with Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11499"
tags: ["JoMoHa", "harness优化", "递归自我改进"]
---

# JoMoHa: Joint Model--Harness Optimization with Reinforcement Learning

JoMoHa用强化学习联合训练harness生成策略与任务执行策略，ALFWorld、WebShop、DBBench平均成功率70.3%，ALFWorld达97.0%。

[阅读原文](https://arxiv.org/abs/2611.11499)

## 内容

arXiv:2611.11499v1 Announce Type: cross
Abstract: The performance of language agents depends jointly on model weights and the harness. Optimizing either alone can be constrained by the other component, limiting overall performance gains. Our analysis of naive alternating training reveals progressive incompatibility between the model and harness, which increasingly interferes with task execution and may also undermine model training, leading to performance degradation. To coordinate the evolution of models and harnesses, we introduce JoMoHa, to our knowledge the first framework to jointly train an executable harness generation policy and a task execution policy through reinforcement learning. JoMoHa outperforms the evaluated weight-only and harness-only baselines and achieves the highest success rates among the evaluated methods on ALFWorld, WebShop, and DBBench, averaging 70.3% and reaching 97.0% on ALFWorld. By learning both task execution and runtime improvement from its own generated trajectories, JoMoHa performs recursive self-improvement (RSI).
