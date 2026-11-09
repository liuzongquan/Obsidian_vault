---
title: "Differentiable Nonlinear Model Predictive Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.01353"
tags: ["NMPC", "灵敏度计算", "acados"]
---

# Differentiable Nonlinear Model Predictive Control

用隐函数定理与平滑最优性条件计算非线性规划解灵敏度，提出SBQP并在acados开源实现，较SOTA提速3倍以上。

[阅读原文](https://arxiv.org/abs/2505.01353)

## 内容

arXiv:2505.01353v3 Announce Type: replace-cross
Abstract: The efficient computation of parametric solution sensitivities is a key challenge in the integration of learning-enhanced methods with nonlinear model predictive control, as their availability is crucial for many learning algorithms. This paper discusses the computation of solution sensitivities of general nonlinear programs using the implicit function theorem and smoothed optimality conditions treated in interior-point methods (IPM). We introduce sequential barrier quadratic programming (SBQP), which generalizes SQP with an IPM quadratic programming (QP) solver by allowing the barrier parameter to approach a prescribed nonnegative target value, recovering classical SQP when this target is zero. Previous works are limited to convex or unconstrained formulations, or lack an implementation for efficient sensitivity evaluation. The publication is accompanied by an efficient open-source implementation within the `acados` framework, providing both forward and adjoint sensitivities for general optimal control problems, achieving speedups exceeding 3x over the state-of-the-art solvers `mpc.pytorch` and `cvxpygen`.
