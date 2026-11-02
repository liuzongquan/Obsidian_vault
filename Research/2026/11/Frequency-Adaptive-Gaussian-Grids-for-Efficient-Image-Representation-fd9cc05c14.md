---
title: "Frequency-Adaptive Gaussian Grids for Efficient Image Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38007"
tags: ["高斯网格", "神经表示", "图像存储"]
---

# Frequency-Adaptive Gaussian Grids for Efficient Image Representation

提出高斯网格混合神经表示，按局部频率自适应分配2D高斯与特征网格，提升解码速度并降低PCIe流量。

[阅读原文](https://arxiv.org/abs/2610.38007)

## 内容

arXiv:2610.38007v2 Announce Type: replace
Abstract: Neural representation has emerged as a powerful tool to mitigate the demand for increasingly higher-resolution images. However, a fundamental trade-off remains between structured (e.g., feature grids, which offer spatial consistency) and unstructured (e.g., 2D Gaussians, which adaptively capture local variances) representations. This choice significantly affects how well an algorithm represents an image. Here, we present Gaussian-Grid, a hybrid neural representation that adaptively integrates structured and unstructured primitives. By dynamically partitioning computation between 2D Gaussian distributions and their attached multi-resolution feature grids based on the local frequency content, Gaussian-Grid automatically optimizes its architecture to match the underlying complexity of the target signal. We evaluate our approach using high-resolution natural images and demonstrate its applications as GPU-native dataset storage, showing $1.24$-$2.14\times$ decoding speed improvement and PCIe data traffic reduction of $23\times$-$176\times$ over JPEG + ZIP data archiving. The results show that Gaussian-Grid maintains small memory footprints while achieving high reconstruction fidelity across a variety of datasets.
