---
title: "The Geometric Wall: Manifold Structure Predicts Layerwise Sparse Autoencoder Scaling Laws"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09887"
tags: ["SAE缩放", "流形几何", "Gemma Scope"]
---

# The Geometric Wall: Manifold Structure Predicts Layerwise Sparse Autoencoder Scaling Laws

跨68层拟合844个Gemma Scope SAE检查点，发现激活流形内在维度与曲率可预测逐层缩放指数。

[阅读原文](https://arxiv.org/abs/2605.09887)

## 内容

arXiv:2605.09887v2 Announce Type: replace-cross
Abstract: SAEs operationalise the linear representation hypothesis: they reconstruct model activations as sparse linear combinations of dictionary atoms hypothesised to represent meaningful linear directions. Their reconstruction error varies sharply across layers in ways that existing scaling laws, fitted at a single layer, do not explain. We contend that this variation is the empirical trace of the changing geometric structure of activation manifolds across depth: as their intrinsic dimension and curvature vary from layer to layer, so does the difficulty of approximating them with sparse linear dictionaries, and SAE width-sparsity scaling becomes a layer-dependent function of manifold structure rather than a single universal law. We conduct the first cross-layer SAE scaling study, fitting per-layer scaling-law surfaces to 844 residual-stream Gemma Scope SAE checkpoints spanning all 68 layers of Gemma 2 2B and 9B, and relating the fitted scaling parameters to four geometric summaries of the activation manifold. We find that manifold geometry predicts the per-layer width-scaling exponent in both models, explaining variation that cannot be reliably captured by layer depth alone. A controlled experiment on 150 synthetic manifolds, where intrinsic dimension and curvature vary independently, further reveals two distinct geometric contributions: intrinsic dimension governs the rate at which reconstruction improves with dictionary width, while curvature governs the residual error at the largest trained width. At the six Gemma showcase layers where richer width grids permit identification of an asymptotic floor, the fitted floors follow the same geometric ordering, consistent with the second-order residual that sparse linear approximations of curved manifolds can leave behind. SAEs thus encounter not merely a finite-resource ceiling but a geometric wall set by the manifold they are trying to reconstruct.
