---
title: "Understanding Gene Expression-to-Image Learning: Spatial Structure and Information Fidelity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17699"
tags: ["GE2I", "基因表达成图", "空间平滑"]
---

# Understanding Gene Expression-to-Image Learning: Spatial Structure and Information Fidelity

研究基因表达转图像学习机制，发现空间平滑与基因级保真存在权衡，一对一基因到像素映射在多种视觉骨干上提升预测。

[阅读原文](https://arxiv.org/abs/2610.17699)

## 内容

arXiv:2610.17699v1 Announce Type: new
Abstract: Single-cell RNA sequencing (scRNA-seq) enables cell-level analysis of biological heterogeneity, but learning effective representations from high-dimensional, unordered gene expression profiles remains challenging. Gene Expression-to-Image (GE2I) offers an effective learning strategy by arranging gene values on pixel grids for convolutional neural networks, but its underlying mechanisms remain unclear. We study GE2I on full-transcriptome data while keeping the network and training procedure fixed. Our results reveal a trade-off between spatial smoothness and gene-level fidelity. Structured mappings produce smooth, low-frequency patterns that support faster early optimization, whereas assigning multiple genes to the same pixel obscures expression differences and can reduce predictive performance. This trade-off explains why random mappings can compete with structured layouts when many genes are represented. One-to-one gene-to-pixel assignment improves prediction across the tested visual backbones even when image smoothness decreases. We further find that the benefits of pretraining and augmentation depend on the backbone and mapping. These findings provide practical guidance for pixel allocation and the transfer of vision priors to gene expression data.
