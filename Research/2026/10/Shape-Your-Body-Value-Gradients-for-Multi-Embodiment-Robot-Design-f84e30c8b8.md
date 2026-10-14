---
title: "Shape Your Body: Value Gradients for Multi-Embodiment Robot Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.00702"
tags: ["值梯度", "多形态机器人", "机器人设计"]
---

# Shape Your Body: Value Gradients for Multi-Embodiment Robot Design

训练多形态通用价值函数，用值梯度作为可微代理优化机器人本体设计参数。

[阅读原文](https://arxiv.org/abs/2606.00702)

## 内容

arXiv:2606.00702v2 Announce Type: replace-cross
Abstract: We propose to turn generalist multi-embodiment value functions into reusable models for robot design. Instead of running a new reinforcement learning co-design loop for each robot, we first train an embodiment-aware policy and value function across many robot designs. After training, the frozen value function is used as a differentiable surrogate to optimize candidate embodiments through value gradients. We evaluate our approach across different robot design settings, from perturbed single robots to held-out robots across morphology classes, with single models trained on up to 50 robots and design spaces of over 1100 continuous embodiment parameters. Beyond optimizing complete embodiments, we show that value gradients can identify performance-limiting design and control parameters, enabling both the optimization and the analysis of new robot designs.
