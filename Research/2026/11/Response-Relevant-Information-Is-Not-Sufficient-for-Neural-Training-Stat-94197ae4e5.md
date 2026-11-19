---
title: "Response-Relevant Information Is Not Sufficient for Neural Training-State Equivalence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23245"
tags: ["训练状态等价", "Transformer", "响应偏差"]
---

# Response-Relevant Information Is Not Sufficient for Neural Training-State Equivalence

研究神经网络训练状态等价性，发现响应相关信息不足以证明检查点处于同一训练状态。

[阅读原文](https://arxiv.org/abs/2611.23245)

## 内容

arXiv:2611.23245v1 Announce Type: cross
Abstract: Response-relevant information is not sufficient evidence that two neural networks are in the same training state. We define training-state equivalence operationally: two checkpoints are equivalent, relative to an intervention family and horizon, if they respond alike when training is perturbed and continues. On fresh runs of a one-layer transformer learning modular addition, response to a weight-decay pulse is highly reproducible relative to between-checkpoint differences (rho\_state = 0.934 at 500 steps), establishing the target as measurable. Fifteen descriptors of weight spectra, representation geometry and optimiser geometry carry within-run response-relevant information beyond weight norm and loss on a development dataset, predicting held-out response deviation across seed blocks. But their apparent 16.1% advantage at matching checkpoints by future response does not separate from a conditional placebo preserving each descriptor's fitted dependence on the conventional observables, and a calibrated positive control makes simple insensitivity an unlikely explanation. Information a decoder can extract need not be organised in the pairwise geometry that similarity judgments require.
