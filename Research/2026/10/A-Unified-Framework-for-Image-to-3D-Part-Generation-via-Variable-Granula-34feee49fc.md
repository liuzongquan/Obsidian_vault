---
title: "A Unified Framework for Image-to-3D Part Generation via Variable Granularity"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31671"
tags: ["FlexPart", "可变粒度", "部件生成"]
---

# A Unified Framework for Image-to-3D Part Generation via Variable Granularity

提出统一图像到3D部件生成框架FlexPart，支持点、框、掩码等可变粒度条件，降低部件倒角距离。

[阅读原文](https://arxiv.org/abs/2610.31671)

## 内容

arXiv:2610.31671v1 Announce Type: new
Abstract: Controllable 3D part generation is pivotal for digital asset creation, yet existing methods lack the flexibility to accommodate diverse user workflows requiring varying levels of control. In this paper, we introduce FlexPart, a unified image-to-3D part generation framework that supports variable-granularity geometric conditions within a single model. By seamlessly integrating heterogeneous inputs, ranging from sparse points to dense bounding boxes and masks, via gated adaptive modulation, FlexPart unlocks a powerful cross-modal synergy. We also propose an asymmetric geometric guidance mechanism that leverages strong spatial priors to align representations across granularities, improving geometric consistency and facilitating inter-task synergy. Under mask conditioning on PartVerseXL, FlexPart reduces Part CD by 16.6% relative to TripoSG + SAM3D and by 10.5% relative to OmniPart, while maintaining competitive whole-mesh quality. The code can be found at https://github.com/Gucci233/FlexPart
