---
title: "Existence of Minimizers for the Gaussian Mumford-Shah Model via Covariance Floors on the Value Distribution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29949"
tags: ["Mumford-Shah", "变分模型", "存在性"]
---

# Existence of Minimizers for the Gaussian Mumford-Shah Model via Covariance Floors on the Value Distribution

证明在高斯Mumford-Shah模型中引入协方差下界可保证能量有下界与极小元存在，并指出尺度无关下界不存在。

[阅读原文](https://arxiv.org/abs/2610.29949)

## 内容

arXiv:2610.29949v1 Announce Type: cross
Abstract: The Gaussian Mumford-Shah model segments an image into regions by minimizing a continuous multivariate Gaussian negative log-likelihood term plus a perimeter penalty. It is used for scalar- and vector-valued images, in particular hyperspectral images, but the existence of a minimizer in general is not guaranteed. The energy is unbounded below whenever the covariance of a single region degenerates, regardless of the perimeter of the regions. A quantitative covariance floor on the covariances of all regions, or equivalently uniform H\"older continuity with exponent at most one of all one-dimensional marginals of the histogram, guarantees a lower bound on the energy and the existence of a minimizer. Our approach therefore shows that existence follows from a property of the histogram of the image, and we furthermore argue that scale-independent covariance floors cannot exist. Admitting a quantitative covariance floor is generic: it holds almost surely for all images with suitable noise. As applications of our theory, we show the convergence of regularized models used in practice and of numerical methods.
