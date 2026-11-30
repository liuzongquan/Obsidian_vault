---
title: "Peeled Depth as a Unified Action Interface for Dexterous World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36535"
tags: ["HOIWorld", "灵巧世界模型", "剥离深度"]
---

# Peeled Depth as a Unified Action Interface for Dexterous World Models

HOIWorld用剥离深度作为统一动作接口，可由双手或物体轨迹驱动，在多个数据集降低位姿误差。

[阅读原文](https://arxiv.org/abs/2611.36535)

## 内容

arXiv:2611.36535v1 Announce Type: new
Abstract: Emerging dexterous world models predict how a scene evolves under hand-object interaction, but are driven by hand trajectories alone. Hand trajectories offer fine-grained control, but the natural command is often what should happen to the object. We present HOIWorld, a flexible dexterous world model that can be driven by bimanual hand trajectories, 6-DoF object trajectories, or both, and imagines whatever the action leaves unspecified. Our key idea is a geometric action compiler that renders scene, camera, and action into a hybrid control video, in which the controlled hands or objects appear as peeled depth that retains surfaces hidden by occlusion, such as self-occluded fingers and grasped objects, and drives our action-biased attention. Trained only on HOT3D, HOIWorld outperforms specialized baselines in both modes on HOT3D and, zero-shot, on EgoDex and OakInk2. Under hand control, it achieves the lowest hand pose error and reduces camera rotation error by 67% over the strongest dexterous world model; under object control, it reduces object pose error by 89% over the strongest object-conditioned generator, while enabling 4D sim-to-real generation and robot retargeting.
