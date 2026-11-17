---
title: "Neural Latent Gaussian Process for 3D reconstruction of Mouse Brain Lipids"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18744"
tags: ["潜空间高斯过程", "脂质重建", "小鼠脑"]
---

# Neural Latent Gaussian Process for 3D reconstruction of Mouse Brain Lipids

提出神经潜空间高斯过程重建小鼠脑三维脂质分布，173种脂质平均相关系数0.613优于各基线。

[阅读原文](https://arxiv.org/abs/2611.18744)

## 内容

arXiv:2611.18744v1 Announce Type: new
Abstract: We address the problem of reconstructing continuous three-dimensional lipid profiles of the mouse brain from lipid measurements acquired only on a sparse set of two-dimensional tissue sections. Using MALDI-MSI measurements from coronal sections of two densely sampled and six sparsely sampled mouse brains, registered to the Allen Mouse Brain Common Coordinate Framework (CCF), we seek to interpolate the measured hundreds of lipid profiles across the unobserved voxels of the reference brain. We introduce a Neural Latent-Space Gaussian Process (LGP) architecture for this task and critically evaluate its ability to reconstruct spatial lipid distributions, using held-out mouse brain sections to assess generalization.
We propose a Gaussian Process prior for the distribution of low-dimensional lipid profiles across the mouse brain (with Mat\'ern or a Riemann manifold kernel). This allows us to encode 3D coordinates in a small number of latent 3D volumes that are then mapped to particular lipids using a multilayer perceptron (MLP). We performed an exhaustive analysis over a range of algorithms from simple linear regression, XGBoost, MLP to state of the art models such as Neural Transcriptomic Field, graph-based SPA3D for spatial omics reconstruction and DEEPSPATIAL. We additionally evaluate GPLFR as an alternative Gaussian-process-based approach.
Across 173 measured lipids, LGP outperforms all evaluated baselines, including recent spatial-omics models and GPLFR, achieving a mean correlation of 0.613 and demonstrating the effectiveness of our approach for sparse 3D lipid interpolation.
