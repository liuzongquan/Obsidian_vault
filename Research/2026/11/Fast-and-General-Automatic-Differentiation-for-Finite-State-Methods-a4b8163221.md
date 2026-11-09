---
title: "Fast and General Automatic Differentiation for Finite-State Methods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.12300"
tags: ["自动微分", "有限状态方法", "morphism-trick"]
---

# Fast and General Automatic Differentiation for Finite-State Methods

提出morphism-trick在半环计算中定制VJP，使有限状态自动机梯度计算比通用AD系统快数个数量级。

[阅读原文](https://arxiv.org/abs/2602.12300)

## 内容

arXiv:2602.12300v2 Announce Type: replace-cross
Abstract: We propose a new method, that we coined the ``morphism-trick'', to integrate custom implementations of vector-Jacobian products in automatic differentiation softwares, applicable to a wide range of semiring-based computations. Our approach leads to efficient and semiring-agnostic implementations of the backward pass of dynamic programming algorithms. For the particular case of finite-state methods, we introduce an algorithm that computes and differentiates the $\oplus$-sum of all paths' weight of a finite-state automaton. Results show that, with minimal effort from the user, our novel library allows computing the gradient of a function w.r.t. to the weights of a finite state automaton orders of magnitude faster than state-of-the-art automatic differentiation systems. Implementations are made available via an open-source library distributed under a permissive license.
