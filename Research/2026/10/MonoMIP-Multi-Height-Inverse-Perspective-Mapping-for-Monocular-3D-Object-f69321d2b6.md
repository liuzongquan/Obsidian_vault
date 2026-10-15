---
title: "MonoMIP: Multi-Height Inverse Perspective Mapping for Monocular 3D Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19071"
tags: ["单目3D检测", "多高度IPM", "MonoMIP"]
---

# MonoMIP: Multi-Height Inverse Perspective Mapping for Monocular 3D Object Detection

提出MonoMIP多高度逆透视映射BEV框架，提升单目3D检测，KITTI达25.84% AP3D。

[阅读原文](https://arxiv.org/abs/2610.19071)

## 内容

arXiv:2610.19071v1 Announce Type: new
Abstract: Monocular 3D object detection methods increasingly rely on depth-guided transformers, but they operate entirely in the perspective image plane where spatial relationships are distorted by foreshortening. We propose MonoMIP, a dual-decoder framework that adds complementary 3D geometric reasoning through Bird's-Eye View (BEV) features constructed via Multi-Height Inverse Perspective Mapping. We perform IPM at K elevation planes spanning ground to rooftop, producing an ordered stack of height-conditioned metric BEV features that reduces above-ground misprojection and exposes depth-dependent appearance variation across planes. A BEV decoder with multi-scale deformable attention aggregates this multi-height evidence per query, while a depth-guided 3D decoder provides complementary perspective-space predictions. Without extra training data, MonoMIP attains 25.84% Moderate AP3D|R40 on KITTI val and 21.66% on the official test set for Car, outperforming recent published monocular methods on both the KITTI and Waymo benchmarks.
