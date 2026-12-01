---
title: "Learning Cocoercive Conservative Denoisers via Helmholtz Decomposition for Poisson Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.08909"
tags: ["CoCo去噪器", "Helmholtz分解", "泊松逆问题"]
---

# Learning Cocoercive Conservative Denoisers via Helmholtz Decomposition for Poisson Inverse Problems

提出可共轭强制保守去噪器与Helmholtz分解训练策略，用于泊松逆问题并给出收敛性证明。

[阅读原文](https://arxiv.org/abs/2505.08909)

## 内容

arXiv:2505.08909v3 Announce Type: replace
Abstract: Plug-and-play (PnP) methods with deep denoisers have shown impressive results in imaging problems. They typically require strong convexity or smoothness of the fidelity term and a (residual) non-expansive denoiser for convergence. These assumptions, however, are violated in Poisson inverse problems, and non-expansiveness can hinder denoising performance. To address these challenges, we propose a cocoercive conservative (CoCo) denoiser, which may be (residual) expansive, leading to improved denoising. Motivated by Helmholtz decomposition, we introduce a training strategy that combines antisymmetric-Jacobian regularization to encourage conservativeness and spectral regularization to encourage cocoercivity. We prove that CoCo denoiser is a proximal operator of a weakly convex function, enabling a restoration model with an implicit weakly convex prior. Convergence of CoCo-ADMM and CoCo-PEGD to stationary points is established under the stated assumptions. Extensive experimental results demonstrate that our approach outperforms closely related methods in both visual quality and quantitative metrics.
