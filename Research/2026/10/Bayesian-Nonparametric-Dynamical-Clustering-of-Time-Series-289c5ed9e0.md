---
title: "Bayesian Nonparametric Dynamical Clustering of Time Series"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.06919"
tags: ["贝叶斯非参数", "时间序列聚类", "HDP"]
---

# Bayesian Nonparametric Dynamical Clustering of Time Series

提出分层Dirichlet过程与GP先验的时变聚类方法，建模未知数量线性动态状态切换。

[阅读原文](https://arxiv.org/abs/2510.06919)

## 内容

arXiv:2510.06919v2 Announce Type: replace-cross
Abstract: We present a method that models the evolution of an unbounded number of time series clusters by switching among an unknown number of regimes with linear dynamics. We develop a Bayesian non-parametric approach using a hierarchical Dirichlet process as a prior on the parameters of a Switching Linear Dynamical System and a Gaussian process prior to model the statistical variations in amplitude and temporal alignment within each cluster. By modeling the evolution of time series patterns, the method avoids unnecessary proliferation of clusters in a principled manner. We perform inference by formulating a variational lower bound for off-line and on-line scenarios, enabling efficient learning through optimization. We illustrate the versatility and effectiveness of the approach through several case studies of electrocardiogram analysis using publicly available databases.
