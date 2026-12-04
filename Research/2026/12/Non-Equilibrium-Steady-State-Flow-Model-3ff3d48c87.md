---
title: "Non-Equilibrium Steady State Flow Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05097"
tags: ["NessFlow", "非平衡稳态", "世界模型"]
---

# Non-Equilibrium Steady State Flow Model

提出NessFlow学习保持平稳分布但携带非零概率流的生成场，避免长时自回归中嵌套多步扩散采样。

[阅读原文](https://arxiv.org/abs/2612.05097)

## 内容

arXiv:2612.05097v1 Announce Type: new
Abstract: We propose the Non-Equilibrium Steady State Flow Model (NessFlow), a novel generative paradigm motivated by non-equilibrium steady-state thermodynamics. Unlike diffusion-based models, which learn a time-dependent transport between distributions, NessFlow learns a field that preserves a stationary distribution while sustaining a nonzero probability flow. Our method enables generative world modeling without nesting multi-step diffusion sampling within long-horizon autoregressive rollouts. To enable tractable training, we introduce NessFlow Matching, an asymptotic matching criterion for learning NessFlow dynamics from discrete data trajectories. Extensive experiments show that our method achieves state-of-the-art efficiency with competitive trajectory fidelity and visual quality in generative world modeling.
