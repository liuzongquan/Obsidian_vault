---
title: "Manifold Embedding of Deep Image Features for Image Matching via Neural Adjoint Maps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05083"
tags: ["神经伴随映射", "图像匹配", "流形嵌入"]
---

# Manifold Embedding of Deep Image Features for Image Matching via Neural Adjoint Maps

基于深度特征流形嵌入构造离散拉普拉斯算子，用神经伴随映射做零样本稠密对应。

[阅读原文](https://arxiv.org/abs/2611.05083)

## 内容

arXiv:2611.05083v1 Announce Type: new
Abstract: Estimating semantic correspondences between different object instances of similar categories in real-world images is a fundamental challenge in computer vision. While the recent progress in foundation models has significantly advanced solutions for such difficult image correspondence problems, respective methods are often insufficiently regularised. For example, common nearest-neighbour matching with foundation model features often results in noisy correspondences, which is particularly prominent when solving for dense correspondences. In this work, we tackle image matching via functional maps, which have been popularised for 3D shape matching due to their powerful spectral formalism utilising an efficient low-dimensional linear representation. However, functional maps require that domains (in our cases the rectangular image grids) are equipped with an informative and non-trivial geometry. To define a meaningful manifold structure for images, we use Galerkin's method from finite elements to derive a discrete Laplace-Beltrami operator (LBO) based on a manifold embedding of deep image features. Further, we leverage a neural adjoint map that allows to represent non-linear mappings. We demonstrate that our method sets the new state of the art among zero-shot image correspondence methods on multiple dense correspondence benchmarks of real-world images. Our code is publicly available: https://github.com/NafieAmrani/NAMI
