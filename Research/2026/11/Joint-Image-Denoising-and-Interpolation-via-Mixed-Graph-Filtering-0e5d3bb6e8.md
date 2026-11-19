---
title: "Joint Image Denoising and Interpolation via Mixed Graph Filtering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24242"
tags: ["图滤波", "图像去噪", "插值"]
---

# Joint Image Denoising and Interpolation via Mixed Graph Filtering

从混合图滤波角度建立去噪与插值的联合优化框架。

[阅读原文](https://arxiv.org/abs/2611.24242)

## 内容

arXiv:2611.24242v1 Announce Type: cross
Abstract: Images often require both denoising and interpolation, yet treating the two tasks separately is suboptimal: interpolation introduces correlated noise that complicates subsequent denoising, while denoising may remove image details useful for interpolation. In this paper, we study joint image denoising and interpolation from a mixed graph filtering perspective, where denoising is modeled using undirected graph filters and interpolation using directed graph filters. We first establish that, under mild conditions, any (pseudo-)linear denoiser and interpolator can be interpreted as solution filters of maximum a posteriori (MAP) estimation problems regularized by undirected and directed graph smoothness priors, respectively. Guided by these results, we formulate graph-based joint denoising and interpolation problems using both directed and undirected graph structures. We characterize when joint denoising/interpolation reduces to a separable pipeline and when a genuinely coupled optimization is required. For the non-separable case, we recover sparse graph operators from given denoisers and interpolators, yielding an efficient linear-system formulation solvable via conjugate gradient. Experimental results demonstrate that our proposed joint framework consistently outperforms separate denoising and interpolation pipelines across multiple denoiser-interpolator combinations.
