---
title: "SN-EDA: Skew-Normal Estimation of Distribution Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26938"
tags: ["SN-EDA", "分布估计算法", "偏正态"]
---

# SN-EDA: Skew-Normal Estimation of Distribution Algorithms

提出偏正态分布估计算法SN-EDA，用偏度修正选择导致的方差损失，24个基准上多数设置显著提升。

[阅读原文](https://arxiv.org/abs/2611.26938)

## 内容

arXiv:2611.26938v2 Announce Type: replace-cross
Abstract: Gaussian estimation of distribution algorithms (EDAs) converge prematurely on slopes, because truncation selection removes most of the variance along the gradient. The usual remedies enlarge the variance or shift the mean. We propose the skew-normal EDA (SN-EDA), which corrects the third moment instead. It samples from a skew-normal distribution whose skewness points along the cumulative path of the mean shifts, while the mean and covariance remain exactly the maximum-likelihood estimates. The estimation step is unchanged, and the skewness needs no control. On a linear function it raises the fraction of the variance that survives selection from 0.29 to 0.53. In a pre-registered test on 24 benchmark functions in 10, 20 and 40 dimensions the skewness, applied through a gate that the test finds dispensable, improves the Gaussian EDA significantly in five of six settings. When the population starts far from the optimum, the error, averaged logarithmically over a run, falls by one to three orders of magnitude, and the gain grows with the magnitude of the skewness as predicted. The skewness adds nothing to the anticipated mean shift, whose offspring distribution we show to be skewed already, and SN-EDA remains behind algorithms that also correct the second moment.
