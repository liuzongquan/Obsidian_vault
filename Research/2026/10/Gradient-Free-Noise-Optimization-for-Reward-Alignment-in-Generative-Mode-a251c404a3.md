---
title: "Gradient-Free Noise Optimization for Reward Alignment in Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.11347"
tags: ["ZeNO", "无梯度优化", "奖励对齐"]
---

# Gradient-Free Noise Optimization for Reward Alignment in Generative Models

提出无梯度ZeNO噪声优化框架，将噪声优化视为路径积分控制，用于扩散/流模型奖励对齐。

[阅读原文](https://arxiv.org/abs/2605.11347)

## 内容

arXiv:2605.11347v3 Announce Type: replace-cross
Abstract: Existing reward alignment methods for diffusion and flow models rely on multi-step stochastic trajectories, making them difficult to extend to deterministic generators. A natural alternative is noise-space optimization, but existing approaches require backpropagation through the generator and reward pipeline, limiting applicability to differentiable settings. To address this, here we present ZeNO (Zeroth-order Noise Optimization), a gradient-free framework that formulates noise optimization as a path-integral control problem, estimable from zeroth-order reward evaluations. When instantiated with an Ornstein--Uhlenbeck reference process and a one-step receding horizon, the repeated update connects to Langevin dynamics targeting a reward-tilted distribution. ZeNO enables effective inference-time scaling and demonstrates strong performance across diverse generators and reward functions, including a protein structure generation task where backpropagation is infeasible.
