---
title: "Trac3R: Pose-Grounded 3D Object Generative Reconstruction via Point Tracing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39800"
tags: ["Trac3R", "位姿接地", "3D重建"]
---

# Trac3R: Pose-Grounded 3D Object Generative Reconstruction via Point Tracing

提出Trac3R将深度点云作为示踪注入形状潜变量，在生成完整形状时定位对应点，实现姿态接地的物体重建。

[阅读原文](https://arxiv.org/abs/2611.39800)

## 内容

arXiv:2611.39800v1 Announce Type: new
Abstract: Estimating the complete geometry and pose of objects from an image is a fundamental capability for 3D scene understanding. Despite significant progress in generative shape reconstruction, the problem of grounding generation in observation for accurate poses remains challenging. We solve this joint shape-and-pose estimation problem by augmenting an image-to-3D object shape generation model to find correspondences between the complete shape and a partial observation, represented as a point cloud from a depth sensor or a depth-prediction neural network, so that the generated shape can be grounded in the observation frame. We amortize the correspondence-finding task into the shape generation process itself, by injecting the conditional point cloud as tracers to the shape latents, and observe where they end up in the fully generated shape. This leads to a simple architecture that is trained with a single shape generation objective, achieving state-of-the-art accuracy and efficiency. We demonstrate the wide applicability of our method on synthetic and real-world object-level and scene-level reconstruction tasks.
