---
title: "Preconditioned Implicit Midpoint Langevin Sampling for Non-Smooth Bayesian Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09980"
tags: ["P-IMLA", "Langevin采样", "贝叶斯成像"]
---

# Preconditioned Implicit Midpoint Langevin Sampling for Non-Smooth Bayesian Imaging

提出预条件隐式中点Langevin采样器P-IMLA，利用Cayley变换使高斯目标在任意步长下精确，并扩展到非光滑正则的近似proximal变体。

[阅读原文](https://arxiv.org/abs/2611.09980)

## 内容

arXiv:2611.09980v1 Announce Type: new
Abstract: We introduce P-IMLA, a preconditioned implicit-midpoint Langevin sampler for high-dimensional log-concave targets with non-smooth regularization. The obstruction is that the large steps enabled by matrix preconditioning are precisely where preconditioned Euler-Maruyama inflates stationary variance. Implicit midpoint removes this surplus via a Cayley-transform identity, making P-IMLA Gaussian-exact at any step size. Beyond Gaussians, whitening transfers the sharp IMLA contraction rate to $\kappa\_{\mathrm{eff}}$, and backward-error analysis gives drift-only rather than Euler-type diffusion bias under explicit smoothness assumptions. An $M$-norm Moreau envelope yields a proximal non-smooth variant with a three-term error budget. Controlled Gaussian and TV-regularized imaging experiments confirm the predicted separation: the unpreconditioned midpoint scheme retains long transients as $\kappa\_f$ grows, whereas P-IMLA remains $\kappa\_{\mathrm{eff}}$-governed and near variance-exact.
