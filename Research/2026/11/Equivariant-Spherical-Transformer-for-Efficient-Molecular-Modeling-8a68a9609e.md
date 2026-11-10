---
title: "Equivariant Spherical Transformer for Efficient Molecular Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.23086"
tags: ["Equivariant Spherical Transformer", "分子建模", "等变GNN"]
---

# Equivariant Spherical Transformer for Efficient Molecular Modeling

论文提出等变球面Transformer模块EST，在OC20、MPtrj、QM9等分子建模基准上取得最优性能。

[阅读原文](https://arxiv.org/abs/2505.23086)

## 内容

arXiv:2505.23086v5 Announce Type: replace-cross
Abstract: Equivariant Graph Neural Networks (GNNs) have significantly advanced the modeling of 3D molecular structure by leveraging group representations. However, message passing built only from exactly equivariant operations can have restricted practical expressiveness at a fixed representation degree. We introduce the Equivariant Spherical Transformer (EST), a plug-and-play module that applies Transformer attention to spherical spatial representations obtained from group representations. EST explicitly mixes information across sampled orientations, unlike prior orientation-wise spherical operations, while retaining a strong approximate equivariant inductive bias through near-uniform spherical sampling. As demonstrated by our experiments on challenging benchmarks like OC20, MPtrj and QM9, EST-based models achieve state-of-the-art performance. For the complex molecular systems within OC20, small models empowered by EST can outperform some larger models and those using additional data. We characterize the ideal closed-domain condition under which the continuous operation is exactly equivariant and empirically quantify the finite-sampling accuracy--equivariance--memory trade-off used in practice.
