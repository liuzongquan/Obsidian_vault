---
title: "AGuide: Guiding Air-Ground Feature Adaptation with Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13919"
tags: ["AGuide", "流匹配", "车路协同感知"]
---

# AGuide: Guiding Air-Ground Feature Adaptation with Flow Matching

用双粒度流匹配提供空对车特征适配的显式监督，并发布OPV2V-Air相机基准。

[阅读原文](https://arxiv.org/abs/2603.13919)

## 内容

arXiv:2603.13919v2 Announce Type: replace
Abstract: Air--ground collaborative perception uses aerial observations to extend vehicle sensing coverage and alleviate occlusion. However, viewpoint differences create a cross-platform representation gap that limits the effective use of aerial information. Existing methods focus on depth estimation, feature interaction, and agent association, with less attention to explicit UAV-to-vehicle feature adaptation. UAV features can be adapted before fusion to bridge this gap, but adapters are typically trained with detection loss alone, which supervises adaptation indirectly through the final predictions. To provide explicit cross-platform supervision, we propose AGuide, a dual-granularity Flow Matching framework that provides explicit cross-platform auxiliary supervision through paired velocity prediction. Object-level Flow Matching captures foreground semantics, while token-level Flow Matching accommodates local cross-view differences. Both branches learn to predict UAV-to-vehicle feature displacements along interpolation paths, providing directional guidance for UAV adaptation alongside detection supervision. We further introduce OPV2V-Air, a camera-based benchmark for air--ground collaborative perception. AGuide improves AP@0.7 by 2.5 percentage points on OPV2V-Air and 4.0 percentage points on V2U4Real, demonstrating more accurate detection in both camera-based simulation and real-world LiDAR-based collaboration.
