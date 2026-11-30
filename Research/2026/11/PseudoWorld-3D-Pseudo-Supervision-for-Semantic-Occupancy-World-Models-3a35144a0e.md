---
title: "PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37459"
tags: ["PseudoWorld", "占据世界模型", "伪标签"]
---

# PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models

提出PseudoWorld，用基础模型生成3D语义伪标签，训练无需人工3D标注的占据世界模型。

[阅读原文](https://arxiv.org/abs/2611.37459)

## 内容

arXiv:2611.37459v1 Announce Type: new
Abstract: 3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution. However, their training typically requires expensive human-labeled 3D semantic annotations derived from LiDAR data. Existing approaches that avoid manual 3D annotations rely on 2D supervision, which provides only indirect constraints on 3D geometry and therefore underperforms. We propose PseudoWorld, a novel framework that leverages foundation models to generate 3D semantic pseudo-labels from posed multi-view images, enabling semantic occupancy world model training without human annotations or LiDAR data. Our pseudo-labeling approach identifies moving objects through long-term motion segmentation and completes their 3D shapes. We employ hybrid-resolution supervision that captures fine object details and harness the per-voxel motion annotations to introduce motion-guided losses, which steer the training of a sparse occupancy world model. PseudoWorld achieves state-of-the-art performance for weakly-supervised occupancy prediction on the established Occ3D-nuScenes benchmark and outperforms prior 3D label-free methods for 4D semantic occupancy forecasting on both Occ3D-nuScenes and Occ3D-Waymo, without using LiDAR depth or 2D semantic labels. Project page: https://pseudoworld.cs.uni-freiburg.de.
