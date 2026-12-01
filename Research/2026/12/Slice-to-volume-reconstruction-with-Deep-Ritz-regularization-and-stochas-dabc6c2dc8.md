---
title: "Slice-to-volume reconstruction with Deep Ritz regularization and stochastic integration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.08309"
tags: ["Deep Ritz", "稀疏切片重建", "神经隐式"]
---

# Slice-to-volume reconstruction with Deep Ritz regularization and stochastic integration

用相场能量与神经隐式表示，从稀疏噪声切片重建三维实体，无需训练数据。

[阅读原文](https://arxiv.org/abs/2508.08309)

## 内容

arXiv:2508.08309v2 Announce Type: replace-cross
Abstract: We present a training-data-free method for reconstructing three-dimensional solids from sparse, noisy planar cross-sections. Sparse cross-sections fundamentally underdetermine the geometry between observed planes, so every reconstruction method supplies a prior. Rather than learn that prior from an offline dataset or identify the reconstruction solely with a minimizer of a continuum regularization functional, we study a prior induced jointly by an anisotropic phase-field energy, a neural implicit representation, stochastic underintegration, and gradient-based optimization. The phase-field objective includes a data term that operates directly on noisy grayscale slices without explicit contour extraction, while the variational energy supplies explicit geometric preferences. Similarly, the neural representation contributes representation-dependent biases including a preference for lower-frequency structure, stochastic quadrature can under-sample narrow transition layers and thereby permit sharp interfaces, and the gradient-based optimization used to train the network couples the above effects and introduces a bias of its own. Across synthetic shapes, the Stanford Bunny, and scan-derived anatomical geometries, the resulting method produces smooth, connected reconstructions from sparse observations without offline training. Our experiments indicate that the interaction of explicit variational regularization with representational, sampling, and optimization biases can itself serve as a useful geometric reconstruction prior.
