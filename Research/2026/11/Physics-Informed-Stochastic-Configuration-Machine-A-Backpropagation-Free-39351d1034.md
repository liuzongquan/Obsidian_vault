---
title: "Physics-Informed Stochastic Configuration Machine: A Backpropagation-Free Neural Network with Fast Training involving Nonlinear Differential Equations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.26549"
tags: ["PI-SCM", "无反向传播", "微分方程"]
---

# Physics-Informed Stochastic Configuration Machine: A Backpropagation-Free Neural Network with Fast Training involving Nonlinear Differential Equations

提出无反向传播的物理信息随机配置机PI-SCM，用线性化最小二乘加速求解微分方程。

[阅读原文](https://arxiv.org/abs/2608.26549)

## 内容

arXiv:2608.26549v2 Announce Type: replace-cross
Abstract: While Physics-Informed Neural Networks (PINNs) have emerged as a transformative paradigm for solving complex differential equations, their reliance on backpropagation-based gradient descent and automatic differentiation (AD) imposes significant computational bottlenecks and severe non-convex optimization challenges. To overcome these fundamental limitations, we propose the Physics-Informed Stochastic Configuration Machine (PI-SCM), a novel backpropagation-free framework for both forward and inverse problems in differential equations. The core mathematical contribution lies in the analytical evaluation of local Jacobians for nonlinear differential operators, which facilitates a linearized representation of the physical loss and projects it into a unified, linearized algebraic subspace. This reformulation allows for the explicit determination of network weights via a sequence of linearized least-squares problems, effectively bypassing the iterative traps of traditional nonlinear optimizers. We develop a progressive algorithmic suite comprising localized construction (PI-SC-I), sliding-window correction (PI-SC-II), and global correction (PI-SC-III), and establish their universal approximation properties. Extensive experiments demonstrate that PI-SCM achieves robust parameter identification and substantially higher predictive accuracy than the PIELM baselines while accelerating training by orders of magnitude compared with standard PINNs. Our work provides a highly efficient and scalable foundation for next-generation, real-time Scientific Machine Learning applications.
