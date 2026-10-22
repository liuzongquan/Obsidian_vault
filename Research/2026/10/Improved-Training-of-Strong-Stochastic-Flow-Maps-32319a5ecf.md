---
title: "Improved Training of Strong Stochastic Flow Maps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29605"
tags: ["随机流映射", "勒让德多项式", "少步采样"]
---

# Improved Training of Strong Stochastic Flow Maps

用移位勒让德多项式表示布朗路径并配合Wong-Zakai目标训练随机流映射，ImageNet四步采样FID-DINOv2较SSFM改善约三倍。

[阅读原文](https://arxiv.org/abs/2610.29605)

## 内容

arXiv:2610.29605v1 Announce Type: cross
Abstract: Stochastic flow maps promise few-step sampling of stochastic differential equations (SDEs) by learning to directly jump between times along the solution path, yet training these models to learn this solution map remains difficult. The primary obstacle is the Brownian path itself: it is an infinite-dimensional object which needs to be passed to the neural network and is nowhere differentiable, which makes the implementation of derivative-based losses that power the state-of-the-art deterministic flow maps just out of reach. We identify two core design principles which address these issues: a) represent the Brownian path with a basis which carries higher-order local information, and b) train with an objective that forces the network to use the full representation of the path, not just the first order. To address this, we leverage the shifted Legendre polynomial expansion with a Wong-Zakai styled objective, unlocking derivative-based losses. Finally, we propose a recipe for fine-tuning large pre-trained flow models into strong stochastic flow maps. We ablate through this design space on several toy problems and use our findings to transform a large flow model into a strong stochastic flow map on ImageNet, achieving roughly a three-fold improvement in FD-DINOv2 over SSFM at four NFE.
