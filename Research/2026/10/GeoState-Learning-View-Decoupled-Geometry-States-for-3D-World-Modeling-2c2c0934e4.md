---
title: "GeoState: Learning View-Decoupled Geometry States for 3D World Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22343"
tags: ["GeoState", "3D世界模型", "视角解耦"]
---

# GeoState: Learning View-Decoupled Geometry States for 3D World Modeling

GeoState把场景状态演化与相机视角解耦，Waymo上优于既有3D世界模型并零样本泛化到KITTI与nuScenes。

[阅读原文](https://arxiv.org/abs/2610.22343)

## 内容

arXiv:2610.22343v1 Announce Type: cross
Abstract: Recent 3D world models increasingly use features from geometry foundation models (GFMs) as predictive world states, benefiting from their rich geometric priors. However, the view dependence of these features entangles scene dynamics with camera-induced variation, making the resulting state evolution harder to predict. We propose GeoState, a view-decoupled geometry representation for predictive 3D world modeling that separates scene-state evolution from camera-dependent observation. Specifically, a scene tokenizer aggregates multi-view GFM features into a view-decoupled scene state, which a geometry decoder queries using camera rays. An autoregressive world model then predicts future scene states, while camera motion is modeled separately. The predicted states can therefore be decoded under either predicted or externally specified cameras, while retaining a single context-derived scale throughout the rollout without per-frame scale alignment. Experiments show that GeoState outperforms prior 3D world models on Waymo, supports geometrically consistent cross-view querying, and generalizes zero-shot to KITTI and nuScenes. Project page: https://hongchang-liu.github.io/GeoState-project-page/
