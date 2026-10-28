---
title: "R\\`enyi-Regularized Flow-Based Variational Inference for Bayesian Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37169"
tags: ["Rényi正则", "变分推断", "贝叶斯校准"]
---

# R\`enyi-Regularized Flow-Based Variational Inference for Bayesian Calibration

论文用Rényi散度正则化流式变分推断，缓解贝叶斯校准中的多峰塌缩。

[阅读原文](https://arxiv.org/abs/2610.37169)

## 内容

arXiv:2610.37169v1 Announce Type: new
Abstract: Variational inference with normalizing flows provides a flexible posterior approximation for Bayesian model calibration, but struggles when the posterior has several modes separated by regions of low probability mass. We study this behavior in a two-parameter twin experiment and regularize the variational objective. Under Gaussian observation errors and a Gaussian prior, the corresponding minimization objective is the expected Tikhonov calibration objective minus the differential entropy of the approximating distribution. However, the expected Tikhonov term favors concentration near one of the modes, while entropy maximization does not guarantee multimodality. We introduce a regularization term based on R\'enyi divergence that encourages the approximate posterior to cover the prior support. In the connected bimodal case, a flow approximation represents both modes; in the case with well-separated modes, the flow and Gaussian mixture frequently miss one mode. The introduced regularization reduces the near-collapse fraction from 50% to 25%. While the regularization improves mode coverage in this experiment, it changes the Bayesian variational objective, introduces a trade-off in approximation accuracy, and does not provide a general solution to mode collapse.
