---
title: "RDCompGS: Rate-Distortion Optimization for Compression of 3D Gaussian Splatting with Image Codecs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19538"
tags: ["3D高斯压缩", "率失真优化", "RDCompGS"]
---

# RDCompGS: Rate-Distortion Optimization for Compression of 3D Gaussian Splatting with Image Codecs

提出RDCompGS进行3DGS率失真优化，H.265/JPEG XL下BD-Rate降低37.84%和49.31%。

[阅读原文](https://arxiv.org/abs/2610.19538)

## 内容

arXiv:2610.19538v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) enables high-quality, real-time novel view synthesis but requires significant storage and transmission resources. Mapping Gaussian attributes to 2D representations enables efficient compression using mature image codecs. However, Gaussian representations that achieve comparable rendering quality are generally treated similarly during optimization, despite substantial differences in coding rate, leading to limited rate-distortion (R-D) performance after compression. To address this limitation, we propose RDCompGS, a 3DGS compression method that enables overall R-D optimization of Gaussian representations with respect to subsequent coding. A differentiable estimate of the coding rate is incorporated into the R-D optimization with rendering distortion. The rate constraint adjustment model further regulates the R-D trade-off across different compression conditions. Extensive experiments on three benchmark datasets demonstrate that RDCompGS achieves average Bj{\o}ntegaard Delta Rate reductions of 37.84% and 49.31% with H.265/HEVC and JPEG XL, respectively. The estimated rate also shows a strong correlation with the actual bit-rate under different compression conditions.
