---
title: "DefO-Flow: Monocular 4D Garment Reconstruction with Shape and Deformation Flows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03960"
tags: ["DefO-Flow", "服装重建", "流匹配"]
---

# DefO-Flow: Monocular 4D Garment Reconstruction with Shape and Deformation Flows

DefO-Flow以形状流与形变流解耦单目4D服装重建，无需模板即达最优精度且运行时间大幅缩短。

[阅读原文](https://arxiv.org/abs/2612.03960)

## 内容

arXiv:2612.03960v1 Announce Type: new
Abstract: Monocular 4D garment reconstruction aims to recover the 3D shape and motion of garments from a single video. Existing methods rely on garment templates or panel parameterizations that limit the range of supported designs. They also enforce temporal consistency either by tying garment motion to the body or through costly per-video optimization. We present DefO-Flow, a flow-matching framework that decouples garment shape from deformation. A shape flow first reconstructs the garment in a canonical A-pose, combining a pretrained 3D shape prior with normal maps fused across frames. A deformation flow then predicts per-frame vertex displacements by completing partial estimates from pixel-to-surface correspondences and depth, using image, geometric, and temporal guidance. Both flows operate on DefO-Voxel, a template-free mesh representation with fixed connectivity that preserves vertex correspondence across frames. To train our model, we introduce DefO-Garment, a synthetic dataset of 4,522 outfit sequences and 9.6M frames with paired canonical and posed meshes. Experiments show that DefO-Flow achieves state-of-the-art accuracy on synthetic data and generalizes to real videos at a fraction of the runtime of competing methods.
