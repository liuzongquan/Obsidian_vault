---
title: "Adaptive Lipschitz-Free Proximal Gradient Methods for Stochastic Composite Nonconvex Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.21099"
tags: ["ALFPG", "随机非凸优化", "自适应步长"]
---

# Adaptive Lipschitz-Free Proximal Gradient Methods for Stochastic Composite Nonconvex Optimization

提出ALFPG自适应无Lipschitz近端梯度框架，无需平滑常数或线搜索，给出有限和与期望问题收敛复杂度并实验验证。

[阅读原文](https://arxiv.org/abs/2502.21099)

## 内容

arXiv:2502.21099v5 Announce Type: replace-cross
Abstract: We propose {\sf ALFPG}, an Adaptive Lipschitz-Free Proximal Gradient framework for stochastic composite nonconvex minimization. It adapts stepsizes from the optimization trajectory without requiring smoothness constants or line search. For finite-sum problems, {\sf ALFPG-FS} combines coordinate-wise stepsizes, Nesterov extrapolation, and a SPIDER estimator; {\sf ALFPG-D} is its full-batch specialization. Under component-wise smoothness, bounded sublevel sets, and separate lower bounds on $f$ and $h$, {\sf ALFPG-FS} achieves expected $\epsilon$-stationarity with $\mathcal O(N+\sqrt N \epsilon^{-2})$ component-gradient evaluations. For expectation problems, we develop {\sf ALFPG-MVR1} and {\sf ALFPG-MVR2} (MVR: Momentum-based Variance Reduction). Both use one fresh sample per iteration. MVR1 uses one stochastic-gradient evaluation; MVR2 uses at most two evaluations at different points with the same sample. MVR1 requires smoothness of the expected loss; MVR2 additionally requires uniformly smooth sample losses. When the regularizer is convex or Lipschitz continuous on its effective domain and stochastic gradients are almost surely bounded, both methods achieve expected $\epsilon$-stationarity using $\widetilde{\mathcal O}(\sigma^2\epsilon^{-4}+\epsilon^{-2})$ and $\widetilde{\mathcal O}(\sigma\epsilon^{-3}+\epsilon^{-2})$ stochastic-gradient evaluations, respectively. Here, $N$ is the number of component functions, $\sigma^2$ bounds the gradient noise variance, and $\widetilde{\mathcal O}$ hides polylogarithmic factors. Neither expectation variant requires prior knowledge of $\sigma$, and both recover $\widetilde{\mathcal O}(\epsilon^{-2})$ complexity in the zero-noise regime. Numerical experiments on sparse phase retrieval, linear eigenvalue problems, and neural network regression show that all four ALFPG variants generally outperform state-of-the-art proximal-gradient baselines.
