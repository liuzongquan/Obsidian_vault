---
title: "A Multi-Modal Approach to 3D Shape Classification: Fusing PointNet and Multi-View Convolutional Neural Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01763"
tags: ["PointNet", "多视角融合", "3D分类"]
---

# A Multi-Modal Approach to 3D Shape Classification: Fusing PointNet and Multi-View Convolutional Neural Networks

融合PointNet与多视角CNN双流特征做3D形状分类，ModelNet40上Top-1达91.05%。

[阅读原文](https://arxiv.org/abs/2612.01763)

## 内容

arXiv:2612.01763v1 Announce Type: new
Abstract: The classification of 3D objects remains a foundational challenge in computer vision, traditionally approached through single-modality representations such as native point clouds or view-based 2D projections. However, single-modality approaches possess inherent structural limitations. 3D-only methods, preserve precise spatial geometry, but often struggle with sparse data and high computational cost. Conversely, 2D-only approaches provide rich visual textures and work well with standard neural networks, but lack global depth perception and are highly sensitive to self-occlusion.
This report presents a hybrid deep learning framework designed to mitigate these drawbacks by integrating both spatial and visual streams. Our architecture employs a dual-stream design: a PointNet-based branch to extract global spatial features from raw point sets and a Multi-view Convolutional Neural Network (MVCNN) branch, utilizing a pretrained ResNet-18 backbone, to capture visual silhouettes from twelve canonical viewpoints. These features are unified through a late fusion mechanism, creating a comprehensive 1536-dimensional descriptor that represents both the physical form and visual appearance of an object.
Evaluated on the ModelNet40 benchmark, the proposed hybrid model achieves a Top-1 Accuracy of 91.05%, demonstrating a significant improvement over single-modality baselines. Further more, the model exhibits strong retrieval stability, evidenced by a mean Average Precision (mAP) of 91.78% that remains consistent across structurally diverse categories. Our results suggest that the fusion of spatial and visual features provides a more resilient representation for 3D understanding, effectively resolving the ambiguities that typically compromise single-modality systems.
