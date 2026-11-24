---
title: "Occupancy Planar Patch: Incremental Probabilistic Bounded-Plane Reconstruction from LiDAR Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28403"
tags: ["LiDAR", "平面重建", "占据栅格"]
---

# Occupancy Planar Patch: Incremental Probabilistic Bounded-Plane Reconstruction from LiDAR Data

提出占据平面块OPP，在距离空间建模LiDAR噪声与自由空间，Oxford Spires等序列上精度最高、地图最紧凑。

[阅读原文](https://arxiv.org/abs/2611.28403)

## 内容

arXiv:2611.28403v1 Announce Type: cross
Abstract: Online surface reconstruction from LiDAR scans requires observation models that respect the sensor's physical measurement geometry. Unlike unordered point sets, LiDAR returns carry anisotropic range noise along known rays, which also implicitly identify free space. We introduce the Occupancy Planar Patch (OPP), an incremental bounded planar patch representation that evaluates surface likelihoods and free space directly in range-space, allowing sensor noise, plane uncertainty, and ray clearance to be explicitly modelled during reconstruction. A single ray-to-patch association weight jointly updates plane geometry, refines surface boundaries, and blends camera imagery. The method is evaluated using six sequences from the Oxford Spires and Multi-Campus datasets. OPP achieves the highest precision and lowest reconstruction error among evaluated methods, while producing stored maps among the most compact. By conservatively admitting surfaces only where geometric evidence is certain, OPP prioritises structural precision over unconstrained completeness, which is well suited for architectural modelling. Geometric reconstruction operates in real time, requiring 81 ms per frame on a representative sequence, with texture projection adding 134 ms.
