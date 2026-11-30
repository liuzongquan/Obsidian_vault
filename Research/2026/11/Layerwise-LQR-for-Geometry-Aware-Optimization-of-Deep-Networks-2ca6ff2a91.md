---
title: "Layerwise LQR for Geometry-Aware Optimization of Deep Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.04230"
tags: ["LLQR", "二阶优化", "LQR"]
---

# Layerwise LQR for Geometry-Aware Optimization of Deep Networks

提出Layerwise LQR框架学习结构化逆预条件器，在ResNet与Transformer上改善优化动态。

[阅读原文](https://arxiv.org/abs/2605.04230)

## 内容

arXiv:2605.04230v2 Announce Type: replace-cross
Abstract: Geometry-aware optimizers such as Newton and natural gradient can improve conditioning in deep learning, but scalable variants such as K-FAC, Shampoo, and related preconditioners usually impose structural approximations early, often discarding cross-layer interactions induced by the network computation. We introduce Layerwise LQR (LLQR), a framework for learning structured inverse preconditioners under a global layerwise optimal-control objective. The starting point is an exact equivalence: the steepest-descent step under a broad class of divergence-induced quadratic models--including Newton, Gauss-Newton, Fisher/natural-gradient, and intermediate-layer metrics--can be written as a finite-horizon Linear Quadratic Regulator (LQR) problem. This formulation serves as a reference that exposes the layerwise dynamics and cost matrices encoding the original dense geometry. We then derive a scalable relaxation that learns diagonal, (E-)Kronecker-factored, or other structured inverse preconditioners by minimizing the LQR objective and reusing them across iterations. The resulting optimizer wraps standard methods while retaining a principled connection to second-order geometry, without forming or inverting the global curvature matrix. Experiments on ResNets and Transformers show that LLQR improves optimization dynamics and often translates these gains into improved final test performance, while adding only modest wall-clock overhead. It establishes LLQR as a practical framework for geometry-aware second-order methods and a reference for evaluating scalable approximations.
