---
title: "Blind Image Restoration via Merging the Manifold Hypothesis, Kernel Method and a Diffusion-like Flow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.00666"
tags: ["盲图像恢复", "流模型", "流形"]
---

# Blind Image Restoration via Merging the Manifold Hypothesis, Kernel Method and a Diffusion-like Flow

提出几何-概率盲图像恢复框架，结合核方法流形分布与得分流，在图像与潜空间定义MPPM模型。

[阅读原文](https://arxiv.org/abs/2510.00666)

## 内容

arXiv:2510.00666v3 Announce Type: replace
Abstract: Blind Image Restoration (BIR) aims to restore degraded images without knowledge of either the type or severity of the degradation. This is a challenging ill-posed inverse problem for which an image prior is essential. We view the prior of an image class as a probability distribution supported on a low-dimensional manifold embedded in the high-dimensional image space. Existing generative approaches primarily model the probability distribution, while the geometric structure is implicit or disregarded. Conversely, geometric approaches do not account for the non-uniform probability distribution on the manifold. We propose a geometric-probabilistic framework for BIR that models these aspects. The probability distribution on the manifold is approximated using a kernel-based method, while a distance from the manifold function induces a geometry-based probability function on the ambient space. This formulation leads to the (Latent) Manifold-Probabilistic Projection Model ((L)MPPM), a restoration model defined in both image and latent spaces. (L)MPPM induces a flow guided by a score field that jointly incorporates geometric and probabilistic information. Evaluated on image restoration tasks and datasets, (L)MPPM consistently outperforms existing approaches, providing empirical evidence for the benefit of incorporating both geometric and probabilistic information into the image prior.
