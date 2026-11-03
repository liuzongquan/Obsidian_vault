---
title: "Finite-Time Online Sample Complexity for Conditional Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01562"
tags: ["条件扩散", "在线样本复杂度", "有限时间"]
---

# Finite-Time Online Sample Complexity for Conditional Diffusion Models

分析在线SGD训练条件扩散模型的有限时间训练与采样误差，给出总变差误差分解。

[阅读原文](https://arxiv.org/abs/2611.01562)

## 内容

arXiv:2611.01562v1 Announce Type: cross
Abstract: We study the finite-time training and sampling error of conditional diffusion models trained by online stochastic-gradient denoising score matching. Rather than assuming access to an exact empirical or population risk minimizer, we analyze the score network produced after a finite number of stochastic-gradient updates under an explicit localized Polyak--\L{}ojasiewicz (PL) condition, stochastic-gradient regularity, and a trajectory-containment assumption. Our analysis separates the network approximation complexity from the online training-sample budget and propagates both errors through the reverse diffusion process. Under anisotropic smoothness, a joint intrinsic-dimensional structure for the data and conditioning variables, sub-exponential tails, and explicit approximation-class compatibility, we obtain a conditional score approximation error of order \[ \widetilde{\mathcal O}\!\left(M^{-\eta\_{\mathrm{app}}}\right), \qquad \eta\_{\mathrm{app}} = \frac{2\alpha\_x} {2\alpha\_x+d\_x'+(\alpha\_x/\alpha\_y)d\_y'}, \] where \(M\) denotes the approximation complexity, \(d\_x'\) and \(d\_y'\) are the intrinsic response and conditioning dimensions, and \(\alpha\_x,\alpha\_y\) are their corresponding smoothness exponents. For \(N=RB\) online denoising samples used by SGD, the finite-time optimization error is controlled explicitly in terms of the PL, smoothness, gradient-noise, and initialization constants. Combining these ingredients with reverse-process stability yields a total-variation bound that decomposes into terminal-initialization, time-discretization, approximation/localization, and finite-time optimization errors.
