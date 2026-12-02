---
title: "ALPS: Annealed Local Penalties for Efficient Sobolev Regularization on Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02038"
tags: ["ALPS", "Sobolev正则", "隐式神经表示"]
---

# ALPS: Annealed Local Penalties for Efficient Sobolev Regularization on Implicit Neural Representations

用邻域输出方差近似梯度范数并随时间收缩邻域，构建退火局部惩罚，缓解噪声信号过拟合并避免昂贵双反传。

[阅读原文](https://arxiv.org/abs/2612.02038)

## 内容

arXiv:2612.02038v1 Announce Type: cross
Abstract: Implicit neural representations (INRs) fit a signal with a coordinate network that can be evaluated between data points. However, on noisy signals, they eventually fit the noise. Penalizing the network's input gradient via Sobolev regularization prevents this, but computing the penalty by automatic differentiation requires expensive double backpropagation. Noise- and local variance-based approximation methods exist, but static cluster sizes risk over-regularization in early training. To remedy this, we introduce Annealed Local Penalties for Efficient Sobolev Regularization (ALPS), which approximates gradient norms via the variance of the network's output over neighborhoods, and shrinks these neighborhoods during training. We prove that, as the clusters shrink, the penalty converges to the network's Dirichlet energy (weighted by cluster covariance) uniformly over compact sets of anchors and for any cluster law with finite second moment. We test ALPS on noisy image INRs as learned by a SIREN network. Our results show that ALPS strongly mitigates overfitting compared to unregularized networks and achieves similar or stronger performance against standard Sobolev regularization techniques. When early-stopped, it achieves similar performance to early-stopped networks without a Sobolev penalty, avoiding the degraded early-stopping performance of fixed-size neighborhood penalties.
