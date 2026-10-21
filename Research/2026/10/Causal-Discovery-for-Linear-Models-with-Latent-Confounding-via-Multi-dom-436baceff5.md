---
title: "Causal Discovery for Linear Models with Latent Confounding via Multi-domain Identifiable Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28134"
tags: ["LinADMG", "因果发现", "潜混杂"]
---

# Causal Discovery for Linear Models with Latent Confounding via Multi-domain Identifiable Representation Learning

提出LinADMG框架，借助多域设置识别噪声变量以学习含潜混杂的线性有向混合图，不依赖非高斯性或无弓形约束，并在模拟与半合成数据上验证。

[阅读原文](https://arxiv.org/abs/2610.28134)

## 内容

arXiv:2610.28134v1 Announce Type: cross
Abstract: Causal discovery with latent confounding is particularly challenging, but a common setting in real-world data. In this work, we focus on linear causal models with latent confounding, represented by acyclic directed mixed graphs (ADMGs). Existing methods that fully identify ADMGs typically assume non-Gaussianity or graphical constraints, such as bow-freeness. In contrast, we propose Linear ADMG Learning (LinADMG), a framework for learning ADMGs for linear causal models through identifiable representation learning. Rather than relying on non-Gaussianity or bow-freeness, LinADMG leverages multi-domain settings to identify the noise variables. We show that the identifiability of the noise variables is sufficient for recovering all direct causal relations, and that, under an additional latent-confounding no-cancellation condition, LinADMG can identify the whole ADMG. We implement LinADMG with four identifiable representation learning approaches from the literature and validate the methods on simulated and semisynthetic datasets.
