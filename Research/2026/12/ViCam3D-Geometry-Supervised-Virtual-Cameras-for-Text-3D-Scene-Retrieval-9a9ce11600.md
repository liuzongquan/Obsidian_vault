---
title: "ViCam3D: Geometry-Supervised Virtual Cameras for Text-3D Scene Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38902"
tags: ["ViCam3D", "文本3D检索", "虚拟相机"]
---

# ViCam3D: Geometry-Supervised Virtual Cameras for Text-3D Scene Retrieval

用几何监督的虚拟相机渲染视图构建可复用视觉索引，与3D检索器融合后双向检索指标显著提升。

[阅读原文](https://arxiv.org/abs/2611.38902)

## 内容

arXiv:2611.38902v1 Announce Type: new
Abstract: Text-3D scene retrieval requires bridging the profound modality gap between natural language and unstructured point clouds. While rendering virtual views offers a promising bridge to leverage powerful pretrained image-text models, the retrieval value of these views strictly depends on which scene surfaces they expose. We present ViCam3D (Virtual Cameras for 3D), a geometry-supervised camera pipeline for bidirectional text-3D scene retrieval. To capture discriminative views without manual annotations, ViCam3D initializes a budgeted camera set via Greedy Surface Coverage and refines their poses using a lightweight network trained to maximize geometric coverage and observation entropy. By rendering these refined views and encoding them with frozen EVA-CLIP, we construct a reusable visual index that completely bypasses per-scene neural representation fitting. A direction-specific score normalization interface then enables seamless, training-free fusion with existing 3D retrievers. Evaluated on the CrossOver ScanNet and 3RScan validation galleries under a compact 12-view budget, our fused macro Rsum3 reaches 86.38 for text-to-scene and 77.53 for scene-to-text. Furthermore, comprehensive evaluations across seven retriever families reveal a key insight: while ensembling pure 2D models yields redundant visual features, fusing our geometry-aware index with 3D-native retrievers unlocks broad and significant complementary gains.
