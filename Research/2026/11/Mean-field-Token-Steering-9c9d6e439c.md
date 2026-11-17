---
title: "Mean-field Token Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19163"
tags: ["平均场控制", "token引导", "薛定谔桥"]
---

# Mean-field Token Steering

将Transformer层间token演化建模为单位球上平均场控制问题，导出最小努力控制并给出球面薛定谔桥解法。

[阅读原文](https://arxiv.org/abs/2611.19163)

## 内容

arXiv:2611.19163v1 Announce Type: cross
Abstract: We consider stochastic token steering through a deep stack of transformer layers as a mean-field control problem for an interacting particle system on the unit sphere, where interactions arise from the attention mechanism. In the mean-field limit, the token population evolves via a controlled integro-partial differential equation where the feedback control acts as a corrective vector field guiding the population toward an aggregate configuration of tokens in the representation space. We deduce the minimum effort control to accomplish this task over a fixed time horizon interpreted as normalized layer depth. We show that the resulting controlled dynamics for the token population can be understood as a mean-field Schr\"odinger bridge adapted to the sphere geometry. Building on this, we propose a novel generalization of the dynamic Sinkhorn recursion to compute the consistent token evolution. Numerical experiments confirm that the proposed approach achieves exact steering of the token population.
