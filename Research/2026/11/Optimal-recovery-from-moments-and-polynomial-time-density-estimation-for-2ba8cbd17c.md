---
title: "Optimal recovery from moments and polynomial-time density estimation for Gaussian location mixtures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36890"
tags: ["密度估计", "高斯混合", "极小极大"]
---

# Optimal recovery from moments and polynomial-time density estimation for Gaussian location mixtures

研究高斯位置混合的矩恢复与样本学习，给出矩恢复的极小极大指数基准，并提出维度、成分数与精度多项式代价的密度估计学习器。

[阅读原文](https://arxiv.org/abs/2611.36890)

## 内容

arXiv:2611.36890v1 Announce Type: new
Abstract: We study Gaussian location mixtures with a common spherical covariance from two sides: how accurately a Gaussian convolution can be recovered from finitely many moments of its mixing law, and at what cost the mixture can be learned from samples. Under an exponential tail budget of scale $s$, Hermite truncation diverges uniformly for $s>1$. We show that the minimax total variation error of recovery from moments through degree $N$ has exponential base $\sqrt{s/(s+2)}$ whenever the dimension is $o(N)$, and we determine its exact order on the line. For mixtures of $k$ components with arbitrary means and weights, we give an improper learner with sample and arithmetic cost polynomial in the dimension, $k$ and the inverse accuracy, in the real-number model and in the bit model. The best previous bound without separation was quasi-polynomial. The learner combines a cover whose radius depends on the component weight, which gives every cell a leakage profile of constant variance, with a conformal summation of the local Hermite series from low-rank moment estimates.
