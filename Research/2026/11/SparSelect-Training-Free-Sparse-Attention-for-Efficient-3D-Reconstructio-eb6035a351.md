---
title: "SparSelect: Training-Free Sparse Attention for Efficient 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.01013"
tags: ["SparSelect", "稀疏注意力", "VGGT"]
---

# SparSelect: Training-Free Sparse Attention for Efficient 3D Reconstruction

提出值感知块选择与关键引导优先的免训练稀疏注意力，比稠密VGGT推理快2.27倍。

[阅读原文](https://arxiv.org/abs/2610.01013)

## 内容

arXiv:2610.01013v2 Announce Type: replace
Abstract: Feed-forward 3D vision models such as VGGT have achieved remarkable progress, unifying camera estimation and dense scene reconstruction in a single pass. However, their quadratic global attention makes long image sequences expensive, while existing sparse methods may favor highly attended yet value-redundant regions. To address these limitations, we introduce SparSelect, a training-free sparse attention method combining value-aware block selection and key-guided prioritization. Our value-aware block selection integrates pooled query-key relevance with value contrast to select high-priority blocks, reducing redundancy while preserving query-relevant and distinctive content. Key-guided prioritization further refines block selection by grouping similar keys and prioritizing key features underrepresented in the initial selection. Experiments on 7Scenes and NeuralRGB-D demonstrate improved pose estimation and reconstruction quality compared with FasterVGGT, together with up to $2.27\times$ faster inference than dense VGGT. Code and evaluation scripts will be made available.
