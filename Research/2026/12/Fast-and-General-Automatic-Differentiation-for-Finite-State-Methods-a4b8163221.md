---
title: "Fast and General Automatic Differentiation for Finite-State Methods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.12300"
tags: ["morphism-trick", "自动微分", "有限状态"]
---

# Fast and General Automatic Differentiation for Finite-State Methods

提出morphism-trick，为半环动态规划提供高效向量-雅可比积，自动微分层快数个量级。

[阅读原文](https://arxiv.org/abs/2602.12300)

## 内容

arXiv:2602.12300v3 Announce Type: replace-cross
Abstract: We propose a new method, that we coined the ``morphism-trick'', to integrate custom implementations of vector-Jacobian products in automatic differentiation softwares, applicable to a wide range of semiring-based computations. Our approach leads to efficient and semiring-agnostic implementations of the backward pass of dynamic programming algorithms. For the particular case of finite-state methods, we introduce an algorithm that computes and differentiates the $\oplus$-sum of all paths' weight of a finite-state automaton. Results show that, with minimal effort from the user, our novel library allows computing the gradient of a function w.r.t. to the weights of a finite state automaton orders of magnitude faster than state-of-the-art automatic differentiation systems. Implementations are made available via an open-source library distributed under a permissive license.
