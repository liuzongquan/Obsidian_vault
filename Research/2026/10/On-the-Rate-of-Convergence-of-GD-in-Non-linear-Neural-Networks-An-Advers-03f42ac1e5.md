---
title: "On the Rate of Convergence of GD in Non-linear Neural Networks: An Adversarial Robustness Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.02095"
tags: ["梯度下降", "对抗鲁棒性", "收敛下界"]
---

# On the Rate of Convergence of GD in Non-linear Neural Networks: An Adversarial Robustness Perspective

证明双神经元ReLU网络梯度下降收敛到最优鲁棒边界的速度下界为Θ(1/ln t)，极为缓慢。

[阅读原文](https://arxiv.org/abs/2603.02095)

## 内容

arXiv:2603.02095v2 Announce Type: replace-cross
Abstract: We study the convergence dynamics of Gradient Descent (GD) in a minimal binary classification setting, consisting of a two-neuron ReLU network and two training instances. We prove that even under these strong simplifying assumptions, while GD successfully converges to an optimal robustness margin, effectively maximizing the distance between the decision boundary and the training points, this convergence occurs at a prohibitively slow rate, scaling strictly as $\Theta(1/\ln(t))$. To the best of our knowledge, this establishes the first explicit lower bound on the convergence rate of the robustness margin in a non-linear model. Through empirical simulations, we further demonstrate that this inherent failure mode is pervasive, exhibiting the exact same tight convergence rate across multiple natural network initializations. Our theoretical guarantees are derived via a rigorous analysis of the GD trajectories across the distinct activation patterns of the model. Specifically, we develop tight control over the system's dynamics to bound the trajectory of the decision boundary, overcoming the primary technical challenge introduced by the non-linear nature of the architecture.
