---
title: "ROOTS: A passive approach to Growing Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39137"
tags: ["ROOTS", "网络生长", "通道宽度"]
---

# ROOTS: A passive approach to Growing Neural Networks

提出ROOTS，通过训练中自适应增长通道宽度求解FLOPs约束下的损失最小化，可在相近时间内找到优于ResNet的Pareto前沿。

[阅读原文](https://arxiv.org/abs/2611.39137)

## 内容

arXiv:2611.39137v1 Announce Type: cross
Abstract: In deep learning, we almost always use an architecture's default channel widths. We revisit this assumption, treating the channel widths as the solution of a constrained optimisation problem, minimising the training loss subject to a budget on a complexity (such as FLOPs), and solve it using growing networks, which adaptively enlarge small seed architectures over the course of training. Previous growing network methods try to predict the value of new neurons at birth, using gradient or curvature estimates. Viewing growth as reversed pruning, we estimate each neuron's contribution to the loss using only the existing training steps. Our method ROOTS can find a near-optimal Pareto front of architectures, including those which pareto-dominate a standard ResNet, in comparable or less time than a single standard training run.
