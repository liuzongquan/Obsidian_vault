---
title: "UGG: Unified Generative Geometry Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14440"
tags: ["UGG", "4D场景", "几何生成"]
---

# UGG: Unified Generative Geometry Model

提出UGG，用统一生成框架联合建模RGB视频、深度与相机位姿，支持稀疏观测下4D理解。

[阅读原文](https://arxiv.org/abs/2611.14440)

## 内容

arXiv:2611.14440v1 Announce Type: new
Abstract: Understanding 4D scenes is a core challenge in visual intelligence, requiring models to jointly capture scene geometry, appearance, and dynamics from partial observations. However, existing approaches are subdivided into feedforward models for direct geometric prediction, and generative models for visual synthesis. We introduce UGG, a unified framework for 4D scene understanding that jointly models RGB video and geometric representations such as depth and camera pose. By assigning different noise levels across modalities and time, UGG formulates visual generation and geometric prediction as conditional completion within a single generative model. This flexible formulation enables the model to learn from diverse, heterogeneous datasets with different subsets of geometric and visual annotations. Furthermore, our generative formulation enables inference-time search over multiple plausible scene hypotheses, using geometric evidence extracted from observed RGB frames to improve geometric prediction without ground truth geometry. We demonstrate UGG's effectiveness over non-unified baselines across camera-controlled video generation, depth estimation, and camera pose prediction, including in challenging sparse observation settings. Code and visualizations are available at https://ugg-model.github.io/
