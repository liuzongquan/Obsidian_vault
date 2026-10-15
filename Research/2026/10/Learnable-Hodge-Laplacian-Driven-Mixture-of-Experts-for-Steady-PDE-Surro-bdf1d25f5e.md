---
title: "Learnable Hodge-Laplacian Driven Mixture of Experts for Steady-PDE Surrogates on Coarse Unstructured Meshes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20585"
tags: ["Hodge拉普拉斯", "专家混合", "PDE代理"]
---

# Learnable Hodge-Laplacian Driven Mixture of Experts for Steady-PDE Surrogates on Coarse Unstructured Meshes

基于离散Hodge拉普拉斯把PDE解按谱尺度分给多个专家并门控重组，在AirFRANS翼型基准上比Transolver降低31%相对L2误差。

[阅读原文](https://arxiv.org/abs/2610.20585)

## 内容

arXiv:2610.20585v1 Announce Type: cross
Abstract: Current approaches for steady partial differential equations surrogate models on unstructured meshes apply a single mixing mechanism to the whole solution. This paper proposes an architecture that partitions the solution among vanilla transformer experts, each focused on a different spectral scale. The partition is built from a discrete Hodge Laplacian $L\_0=\star\_0^{-1} d\_0^{\top}\star\_1 d\_0$, that serves as a fitting layer measuring high-frequency content. A gating mechanism takes the mesh as input and produces the per-vertex weights that recombine the expert outputs. AirFRANS is a steady Reynolds-averaged Navier--Stokes (RANS) airfoil benchmark. We evaluate our approach in a reduced remeshed version of the benchmark with each unstructured mesh counting 9.6K faces and 4.9K vertices. We compare our approach with the Transolver on the same dataset and dataset slit. Our approach reduces relative $L\_2$ error by 31\% and interior mean squared error by 47\%.
