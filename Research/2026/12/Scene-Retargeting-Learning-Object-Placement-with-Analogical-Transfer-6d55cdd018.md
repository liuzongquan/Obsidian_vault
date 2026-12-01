---
title: "Scene Retargeting: Learning Object Placement with Analogical Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36801"
tags: ["Scene Retargeting", "物体布局", "类比迁移"]
---

# Scene Retargeting: Learning Object Placement with Analogical Transfer

形式化场景重定向任务，将参考房间的功能布局迁移到新平面图和物体清单，在3D-FRONT布局生成上优于现有方法。

[阅读原文](https://arxiv.org/abs/2609.36801)

## 内容

arXiv:2609.36801v2 Announce Type: replace
Abstract: Interactive simulations of embodied AI or spatial computing applications build on realistic 3D scenes that support daily activities. However, sparse, irregular layout structures impose scene-specific physical constraints, making it hard to define a generalizable framework for generating similar functional context. We formalize Scene Retargeting as transferring the functional arrangement of a reference room to a new floor plan and object inventory, rather than relying on textual descriptions or standardized pairwise relationships. Our cluster-wise transfer reproduces the arrangement within each functional group under mismatched inventories and adapts group placement to the target floor plan. We optimize to preserve the rich semantic context of individual clusters by respecting the spatial distribution of foundation features. We can then impose physical constraints to refine wall contacts, pairwise alignment, or clear passageways and openings. Our framework outperforms state-of-the-art methods on layout generation on the 3D-FRONT dataset, and demonstrates downstream applications including real-to-sim transfer, analogical trajectory transfer, and multi-reference composition.
