---
title: "3DVLA: Enhancing Vision-Language-Action Models via 3D Spatial and Instance Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29416"
tags: ["3DVLA", "三维实例理解", "VLA"]
---

# 3DVLA: Enhancing Vision-Language-Action Models via 3D Spatial and Instance Understanding

为现有VLA模型加入多视图一致的三维特征、实例token与遮挡补全，在LIBERO-Plus等显著提升。

[阅读原文](https://arxiv.org/abs/2605.29416)

## 内容

arXiv:2605.29416v2 Announce Type: replace-cross
Abstract: Vision-Language-Action models have achieved remarkable progress in robotic manipulation, yet they suffer from a critical limitation: a lack of 3D scene understanding. This deficiency manifests as three intertwined challenges: weak extraction of 3D spatial positions without enforcing multi-view consistency, inadequate 3D instance understanding, and fragile reasoning under occlusion. Although mature 3D perception methods exist, their direct integration into VLA pipelines is hindered by architectural incompatibility and by heavy reliance on costly instance-level annotations. To address these challenges, we propose 3DVLA, a framework compatible with existing VLA models, which introduces 3D understanding without requiring extra manual labels or discarding VLM priors. Specifically, 3DVLA tackles the three challenges through: (1) pervasive 3D feature encoding with explicit multi-view consistency constraints across all modalities and a Spatially-Conditioned Geometry Aggregation method, (2) an object-centric 3D instance module with high-level instance tokens for 3D instance awareness, and (3) a masked self-supervised 3D encoding branch that retains its predictor for visual token completion to handle occlusions. We integrate 3DVLA with multiple VLA baselines and evaluate on LIBERO-Plus, RoboTwin 2.0, and real-world settings. Results show consistent and significant gains in manipulation performance, validating both the effectiveness and plug-and-play compatibility of our approach.
