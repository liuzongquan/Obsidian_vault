---
title: "Centerline-Guided Multi-Class Road Surface Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28544"
tags: ["道路分割", "中心线引导", "多类分割"]
---

# Centerline-Guided Multi-Class Road Surface Segmentation

提出中心线引导多类道路分割，CHN6-CUG完整路面IoU 65.53%并减少假阳性。

[阅读原文](https://arxiv.org/abs/2611.28544)

## 内容

arXiv:2611.28544v1 Announce Type: new
Abstract: Road-surface extraction from satellite imagery supports geo- graphic mapping, but a binary mask leaves road axes, transverse extent, and junction structure implicit. Learning these proper- ties together is challenging because narrow corridors, merging roads, and occlusions require different geometric cues. We present a centerline-guided multi-class segmentation framework that makes these dependencies explicit. A hierarchical encoder sup- plies shared features, while predicted centerline features and soft probabilities condition specialized regular, intersection, and over- pass decoders. A two-component width branch supplies transverse geometry to regular-surface decoding, and learned feature fusion produces the complete road mask. Unlike independent prediction heads or a fixed union of component masks, this design exchanges geometric information during decoding while retaining separately inspectable outputs. Evaluation of the four-semantic-output con- figuration on CHN6-CUG achieves 65.53% complete-surface IoU, improving on a binary SegFormer-B4 baseline by 1.01 percentage points and reducing false-positive pixels by 11.94%. The results support geometry-aware surface refinement and a richer raster representation for road-map inspection.
