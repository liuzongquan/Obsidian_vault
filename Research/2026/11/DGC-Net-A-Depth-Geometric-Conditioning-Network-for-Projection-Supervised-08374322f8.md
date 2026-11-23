---
title: "DGC-Net: A Depth-Geometric Conditioning Network for Projection-Supervised OCTA Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27854"
tags: ["DGC-Net", "OCTA分割", "深度几何"]
---

# DGC-Net: A Depth-Geometric Conditioning Network for Projection-Supervised OCTA Segmentation

提出DGC-Net，用深度矩条件与整体深度几何调制解码投影特征，OCTA-500 6mm与3mm子集mIoU分别达83.58%和88.62%。

[阅读原文](https://arxiv.org/abs/2611.27854)

## 内容

arXiv:2611.27854v1 Announce Type: new
Abstract: OCTA segmentation is commonly formulated as a projection supervised task: models observe 3D volumetric scans but are supervised by 2D en-face semantic maps. Existing 2D and 3D-to-2D methods either discard axial information or compress depth responses into latent projections, leaving vessel crossings, diffuse capillary regions, and FAZ boundaries vulnerable to projection-induced ambiguity. We propose DGC-Net, a Depth-Geometric Conditioning Network that recasts 3D-to-2D OCTA segmentation as depth-geometrically conditioned prediction, where projected features are decoded with compact descriptors of axial vascular evidence. DGC-Net preserves local depth geometry through Depth-Moment Conditioning (DM), which injects axial localization and dispersion cues into the projection stream, and captures global depth layout through Holistic Depth-Geometry Modulation (HDM), which derives a raw-volume axial prior for final 2D decoding. Experiments on the OCTA-500 6mm and 3mm subsets show that DGC-Net achieves 83.58% and 88.62% mIoU, respectively, reaching state-of-the-art performance.
