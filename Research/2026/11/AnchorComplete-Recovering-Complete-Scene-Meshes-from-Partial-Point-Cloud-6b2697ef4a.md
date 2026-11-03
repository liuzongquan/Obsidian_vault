---
title: "AnchorComplete: Recovering Complete Scene Meshes from Partial Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03228"
tags: ["AnchorComplete", "点云补全", "场景网格"]
---

# AnchorComplete: Recovering Complete Scene Meshes from Partial Point Clouds

AnchorComplete以部分点云为条件生成完整场景网格，保持观测几何且稀疏视角下优于基线。

[阅读原文](https://arxiv.org/abs/2611.03228)

## 内容

arXiv:2611.03228v1 Announce Type: new
Abstract: Most image-based 3D reconstructors primarily recover visible surfaces, producing partial point clouds with large holes and leaving unobserved geometry unresolved. To address this limitation, we introduce AnchorComplete, a framework that reconstructs complete scene meshes from partial point clouds while preserving observed geometry and supporting scenes of varying scales. Building on TRELLIS.2, our method combines partial-point conditioning, which integrates global scene tokens with local spatial evidence to anchor generation to the input, and metric-scale coarse-to-fine generation, which progressively refines scene geometry within fixed-size windows while maintaining global structural consistency. Experiments on Replica and SCRREAM demonstrate that AnchorComplete consistently outperforms strong baselines in complete-scene reconstruction, particularly under sparse-view settings.
