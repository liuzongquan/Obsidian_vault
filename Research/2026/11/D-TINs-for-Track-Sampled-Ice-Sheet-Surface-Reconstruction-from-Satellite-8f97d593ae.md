---
title: "D-TINs for Track-Sampled Ice Sheet Surface Reconstruction from Satellite Altimetry Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12894"
tags: ["D-TIN", "冰盖重建", "卫星测高"]
---

# D-TINs for Track-Sampled Ice Sheet Surface Reconstruction from Satellite Altimetry Data

提出D-TIN，对卫星测高轨道采样数据做Delaunay插值重建冰盖表面，RMSE降低12.1-23.6米。

[阅读原文](https://arxiv.org/abs/2611.12894)

## 内容

arXiv:2611.12894v1 Announce Type: cross
Abstract: Satellite altimetry samples ice sheets densely along tracks but sparsely across tracks, with frequent gaps in spatial coverage. We study the impact of this irregular support on surface reconstruction and introduce a new method, D-TIN, that applies Delaunay triangulation and barycentric interpolation directly to observed locations. A spatial holdout removes contiguous track intervals and nearby same-pass observations. We compare D-TIN with two common workflows, kriging and tile-based polynomial interpolation, to evaluate its accuracy and computational efficiency. Across seven ICESat-1 campaigns, D-TIN reduces RMSE by 12.1 m to 23.6 m relative to independent 5 km tile and polynomial based reconstruction. Its aggregate accuracy is close to the ordinary kriging workflow using a 1 km grid on the commonly used GStatSim platform while its median runtime is 252 times lower. A fixed-weight multiscale extension of D-TIN, called MS-D-TIN, gives the lowest aggregate RMSE, 67.5 m, while retaining the low computational cost of the D-TIN family.
