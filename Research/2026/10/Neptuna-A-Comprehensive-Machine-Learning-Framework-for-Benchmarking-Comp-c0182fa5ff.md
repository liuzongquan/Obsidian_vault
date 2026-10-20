---
title: "Neptuna: A Comprehensive Machine Learning Framework for Benchmarking Complex Multiphase Flows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.22280"
tags: ["Neptuna", "多相流", "PDE代理"]
---

# Neptuna: A Comprehensive Machine Learning Framework for Benchmarking Complex Multiphase Flows

发布Neptuna多相流机器学习基准，含3TB高保真数据，并系统评测多种代理模型与复合损失。

[阅读原文](https://arxiv.org/abs/2607.22280)

## 内容

arXiv:2607.22280v3 Announce Type: replace-cross
Abstract: Compressible multiphase flows involving shocks and material interfaces arise in applications such as bubble collapse and droplet breakup, where strong nonlinear interactions produce complex interface deformation, mixing, and multiscale dynamics. Developing reliable machine learning surrogates for these flows remains challenging due to the simultaneous presence of compressibility, sharp discontinuities, and multiphase effects. In this work, we introduce the first large-scale benchmark specifically designed for shock-driven compressible multiphase flows, comprising 3 TB of high-fidelity 2D and 3D datasets featuring shock-induced bubble collapse and droplet breakup. We evaluate diverse surrogate model families on our benchmarking framework: Neptuna, including convolutional, spectral, transformer-based, and pre-trained PDE foundation models. Beyond standard MSE training, we investigate composite losses that combine MSE with Sobolev, interface-aware, and structure-aware terms, along with adaptive loss balancing using SoftAdapt and GradNorm. Evaluation includes pointwise, spectral, feature-focused, structural, and physics-informed metrics. Results show that no single model performs best across all datasets and metrics, while composite losses significantly improve interface preservation and spectral fidelity. Among adaptive weighting strategies, SoftAdapt provides the most consistent improvements with almost no overhead compared to MSE-only training. The benchmarking repository and the dataset are made available at \url{https://tumaer.github.io/Neptuna/}
