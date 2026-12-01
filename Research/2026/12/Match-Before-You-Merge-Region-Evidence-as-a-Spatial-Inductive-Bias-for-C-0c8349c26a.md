---
title: "Match Before You Merge: Region Evidence as a Spatial Inductive Bias for Cross-View Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40369"
tags: ["跨视角定位", "区域证据", "卫星-UAV"]
---

# Match Before You Merge: Region Evidence as a Spatial Inductive Bias for Cross-View Localization

提出match-before-merge头，保留patch级区域证据做卫星到无人机目标定位，mAcc提升8.15点。

[阅读原文](https://arxiv.org/abs/2611.40369)

## 内容

arXiv:2611.40369v1 Announce Type: new
Abstract: Satellite-to-UAV object localization uses a box on a satellite image to specify the building to locate in an oblique UAV view. Changes in visible surfaces, scale, and orientation make it difficult to place the box precisely even when the building is correctly identified. We introduce a match-before-merge head that preserves patch-level spatial evidence for center prediction. Each prompted satellite patch first produces a normalized matching distribution over the UAV grid. The head combines these distributions in proportion to each patch's coverage by the query box. Each target-grid location casts a center vote with a learned bounded offset, and the head predicts the box center as the expectation of these votes under the combined distribution. After 2,000 updates, our head reaches 57.40% mean direct-box accuracy (mAcc) on 384 CMA-Loc development queries. This is 8.15 percentage points above a pooled control with the same head capacity and initialization, isolating the effect of aggregation order. Relative to a paired direct-box baseline, our head reaches the same accuracy in approximately one-sixth as many updates, as estimated by interpolation on the strict learning curve, at comparable cost per update. At the final checkpoint, our head improves direct-box mAcc by 1.34 percentage points on the six-city validation set and 1.30 points in a held-out city. On the six-city set, the gain is 0.24 points at an intersection-over-union threshold of 0.50 and 3.72 points at 0.90, showing that the final gains concentrate where precise box placement matters most.
