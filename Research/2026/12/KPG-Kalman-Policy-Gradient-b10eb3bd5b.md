---
title: "KPG: Kalman Policy Gradient"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03626"
tags: ["KPG", "卡尔曼滤波", "策略梯度"]
---

# KPG: Kalman Policy Gradient

提出KPG用卡尔曼滤波递归估计自然梯度预条件，在MuJoCo上匹配或超过基线。

[阅读原文](https://arxiv.org/abs/2612.03626)

## 内容

arXiv:2612.03626v1 Announce Type: cross
Abstract: We introduce \textbf{Kalman Policy Gradient (KPG)}, a novel policy optimization algorithm that formulates policy updates as a recursive state estimation problem. By leveraging the Kalman filtering recursion, KPG maintains a running estimate of the inverse preconditioner matrix without explicit matrix inversion. We prove rigorously that the resulting updates are mathematically equivalent to the Natural Policy Gradient (NPG) direction. On the theoretical side, we establish stationary convergence guarantees with a sample complexity of $\mathcal{O}(\varepsilon^{-2})$ to reach an $\varepsilon$-stationary point, which matches standard rates for both PG and NPG methods. Furthermore, under standard regularity assumptions, we provide global convergence guarantees with a sample complexity of $\mathcal{O}(\varepsilon^{-3})$, which matches NPG and improves over vanilla PG by one order of magnitude. Empirically, we evaluate KPG on a diverse set of MuJoCo benchmarks. KPG consistently outperforms or matches strong baselines, including TRPO, PPO, K-FAC, and Diagonal Fisher, which demonstrates that recursive Kalman-based preconditioning offers a principled and computationally efficient path to natural gradient policy optimization.
