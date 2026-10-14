---
title: "Hierarchical Frequency-Domain Compression of Implicit Geometric Representations for Large-Scale Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32789"
tags: ["点云压缩", "频域压缩", "隐式几何"]
---

# Hierarchical Frequency-Domain Compression of Implicit Geometric Representations for Large-Scale Point Clouds

提出隐式几何场加分层频域压缩框架，在八百万点云上实现更高压缩比。

[阅读原文](https://arxiv.org/abs/2609.32789)

## 内容

arXiv:2609.32789v2 Announce Type: replace
Abstract: Large-scale point cloud representations of complex geome tries incur prohibitive computational and memory costs, necessitating compressed implicit representations. To ad dress this, we propose a unified framework comprising im plicit geometric field representation, hierarchical frequency domain compression, and conditional high-frequency predic tion. Specifically, an unordered point cloud is mapped to an implicit field defined within its physical bounding box. A smooth Fourier pyramid is then constructed, where com pact low-frequency components capture the global geometry. Inter-scale high-frequency residuals are encoded to preserve the spatial information required for reconstructing fine geo metric details. To restore the high-frequency information lost during compression, we develop a hierarchical 3D neural net work. The reconstructed implicit field is converted back into a point cloud through isosurface extraction. Experiments on a complex-boundary point cloud with more than eight mil lion points demonstrate that the proposed method achieves a higher compression ratio than existing point cloud compres sion methods while maintaining comparable reconstruction quality.
