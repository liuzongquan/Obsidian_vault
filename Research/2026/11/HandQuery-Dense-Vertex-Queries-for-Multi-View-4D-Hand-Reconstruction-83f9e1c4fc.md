---
title: "HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36369"
tags: ["HandQuery", "4D手部重建", "多视图融合"]
---

# HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction

HandQuery用稠密顶点查询与不确定性多视图MANO拟合，从标定多视角视频重建4D手部网格。

[阅读原文](https://arxiv.org/abs/2611.36369)

## 内容

arXiv:2611.36369v1 Announce Type: new
Abstract: High-accuracy hand motion capture typically relies on marker-based optical systems or instrumented gloves, yet applications such as visual imitation learning and hand-object interaction analysis require faithful visual observations of bare hands. Existing markerless methods often process views independently or aggregate them frame by frame, leaving complementary evidence across cameras and time underexploited. We present HandQuery, a dense 4D hand reconstruction framework for synchronized and calibrated multi-view videos. HandQuery integrates spatial, temporal, and geometry-aware cross-view fusion within the visual encoder, then uses independent MANO vertex queries to predict dense 2D surface landmarks, visibility, and uncertainty. This formulation supports flexible vertex selection during both training and inference. Uncertainty-aware multi-view MANO fitting integrates the predicted 2D observations into 4D hand meshes. To provide consistent dense supervision and broaden training diversity, we construct synthetic multi-view hand videos with varied appearances and camera configurations. Experiments demonstrate strong accuracy across five real-world benchmarks and robustness to fewer cameras. In zero-shot evaluation on a newly captured studio dataset, HandQuery reduces mean per-vertex error by approximately 39% relative to the strongest baseline. Code and models: https://reconworldlab.github.io/handquery/.
