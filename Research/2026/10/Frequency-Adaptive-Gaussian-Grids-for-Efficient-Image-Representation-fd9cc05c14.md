---
title: "Frequency-Adaptive Gaussian Grids for Efficient Image Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38007"
tags: ["Gaussian-Grid", "图像表示", "频域自适应"]
---

# Frequency-Adaptive Gaussian Grids for Efficient Image Representation

提出按局部频率内容在2D高斯与多分辨率特征网格间分配计算的混合图像表示，解码速度提升1.24至2.14倍。

[阅读原文](https://arxiv.org/abs/2610.38007)

## 内容

arXiv:2610.38007v1 Announce Type: new
Abstract: Neural representation has emerged as a powerful tool to mitigate the demand for increasingly higher-resolution images. However, a fundamental trade-off remains between structured (e.g., feature grids, which offer spatial consistency) and unstructured (e.g., 2D Gaussians, which adaptively capture local variances) representations. This choice significantly affects how well an algorithm represents an image. Here, we present Gaussian-Grid, a hybrid neural representation that adaptively integrates structured and unstructured primitives. By dynamically partitioning computation between 2D Gaussian distributions and their attached multi-resolution feature grids based on the local frequency content, Gaussian-Grid automatically optimizes its architecture to match the underlying complexity of the target signal. We evaluate our approach using high-resolution natural images and demonstrate its applications as GPU-native dataset storage, showing $1.24$-$2.14\times$ decoding speed improvement and PCIe data traffic reduction of $23\times$-$176\times$ over JPEG + ZIP data archiving. The results show that Gaussian-Grid maintains small memory footprints while achieving high reconstruction fidelity across a variety of datasets.
