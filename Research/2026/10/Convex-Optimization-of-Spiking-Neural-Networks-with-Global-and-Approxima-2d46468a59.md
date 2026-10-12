---
title: "Convex Optimization of Spiking Neural Networks with Global and Approximation Guarantees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08022"
tags: ["脉冲神经网络", "凸优化", "全局最优"]
---

# Convex Optimization of Spiking Neural Networks with Global and Approximation Guarantees

将脉冲神经网络训练等价为凸优化问题，证明零对偶间隙并给出随机代理的高概率近似保证。

[阅读原文](https://arxiv.org/abs/2605.08022)

## 内容

arXiv:2605.08022v3 Announce Type: replace-cross
Abstract: Spiking neural networks (SNNs) have been proposed as energy-efficient alternatives to deep neural networks. Their training is non-convex and involves a non-differentiable spike function, so existing methods offer no guarantee of reaching a global optimum. We address this issue by formulating SNN optimization as an equivalent convex optimization problem. Specifically, we show that the weight-decay-regularized training problem for a class of threshold RNNs, including leaky integrate-and-fire SNNs, has zero duality gap and the same optimal value as a convex program. Since the resulting convex programs can have exponentially many variables in the amount of data, we introduce a practical randomized surrogate and establish a high-probability guarantee on its approximation quality. Empirically, the best convex variant outperforms surrogate-gradient training on addition and first-last-XOR, matches its performance on sequential MNIST, and trails a reservoir baseline on base-3 and base-5 addition.
