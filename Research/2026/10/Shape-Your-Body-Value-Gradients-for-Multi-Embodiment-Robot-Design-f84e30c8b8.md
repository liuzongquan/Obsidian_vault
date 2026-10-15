---
title: "Shape Your Body: Value Gradients for Multi-Embodiment Robot Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.00702"
tags: ["价值梯度", "多本体机器人", "设计优化"]
---

# Shape Your Body: Value Gradients for Multi-Embodiment Robot Design

提出将多本体价值函数作为可微代理，通过价值梯度优化机器人设计，支持最多50个机器人形态。

[阅读原文](https://arxiv.org/abs/2606.00702)

## 内容

arXiv:2606.00702v2 Announce Type: replace-cross
Abstract: We propose to turn generalist multi-embodiment value functions into reusable models for robot design. Instead of running a new reinforcement learning co-design loop for each robot, we first train an embodiment-aware policy and value function across many robot designs. After training, the frozen value function is used as a differentiable surrogate to optimize candidate embodiments through value gradients. We evaluate our approach across different robot design settings, from perturbed single robots to held-out robots across morphology classes, with single models trained on up to 50 robots and design spaces of over 1100 continuous embodiment parameters. Beyond optimizing complete embodiments, we show that value gradients can identify performance-limiting design and control parameters, enabling both the optimization and the analysis of new robot designs.
