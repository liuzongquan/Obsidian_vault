---
title: "Stitch4D: 4D Urban Reconstruction from Sparse Multi-Location Observations via Spatio-Temporal Interpolation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07923"
tags: ["Stitch4D", "4D重建", "稀疏视角"]
---

# Stitch4D: 4D Urban Reconstruction from Sparse Multi-Location Observations via Spatio-Temporal Interpolation

提出Stitch4D，通过合成桥接视角改善稀疏多视角城市4D重建，并发布U-S4D。

[阅读原文](https://arxiv.org/abs/2604.07923)

## 内容

arXiv:2604.07923v3 Announce Type: replace
Abstract: Dynamic urban environments are often captured by cameras placed at spatially separated locations with little or no view overlap. However, most existing 4D reconstruction methods assume densely overlapping views and struggle under sparse multi-location observations, producing unstable reconstructions in unobserved intermediate regions. To address this practical yet underexplored setting, we propose Stitch4D, a unified 4D reconstruction framework that compensates for missing spatial coverage in sparsely observed urban environments. Stitch4D synthesizes intermediate \emph{bridge views} between distant camera locations and jointly optimizes real and synthesized observations in a unified coordinate frame with inter-location consistency constraints. By recovering intermediate spatial coverage before optimization, Stitch4D mitigates geometric collapse and improves reconstruction stability in sparse regions. To evaluate this setting, we introduce Urban Sparse 4D (U-S4D), a controlled CARLA-based benchmark for free-viewpoint reconstruction under sparse multi-location configurations. Experiments on U-S4D show that Stitch4D consistently outperforms representative 4D reconstruction baselines in image-quality metrics. These results suggest that recovering intermediate spatial coverage is an effective strategy for stabilizing 4D reconstruction in sparse urban environments. The project page is provided in https://stitch4d-project-page.vercel.app/.
