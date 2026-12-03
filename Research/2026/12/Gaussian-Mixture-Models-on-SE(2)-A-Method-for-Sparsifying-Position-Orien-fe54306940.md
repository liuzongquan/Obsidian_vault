---
title: "Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04094"
tags: ["SE(2)", "高斯混合模型", "EM算法"]
---

# Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data

为SE(2)上的高斯混合模型提出半角高斯与EM拟合，用于位置-方向数据稀疏化与交叉结构分离。

[阅读原文](https://arxiv.org/abs/2612.04094)

## 内容

arXiv:2612.04094v1 Announce Type: new
Abstract: The roto-translation group $\mathrm{SE}(2)$ provides a natural domain for representing image data with position and orientation information, enabling orientation-aware processing of features such as lines, edges, crossings, and bifurcations. It is therefore desirable to identify and group such directional substructures with a representation that is computationally efficient, compact, and interpretable for downstream applications. In this paper, we present an expectation-maximization (EM) algorithm for fitting Gaussian mixture models on $\mathrm{SE}(2)$. EM based on exact Riemannian Gaussians on $\mathrm{SE}(2)$ is computationally prohibitive. We therefore introduce the half-angle Gaussian as an efficient and analytically tractable substitute, whose normalization constant is expressed directly in terms of the covariance. Furthermore, we derive interpretable first-order optimality conditions for its mean (the half-angle mean), which admits numerical, and in some cases analytical, solutions. Our formulation avoids the expensive Fr\'echet mean estimation from the exact Riemannian setting and instead relies on a refinement procedure from the bi-invariant mean on $\mathrm{SE}(2)$ that serves as a good initial approximation. We demonstrate promising results for grouping and sparsifying lifted image data, including effective separation of crossing structures that are difficult to resolve with purely Euclidean methods.
