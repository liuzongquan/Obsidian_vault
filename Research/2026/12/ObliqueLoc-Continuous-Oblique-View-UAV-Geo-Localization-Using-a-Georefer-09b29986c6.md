---
title: "ObliqueLoc: Continuous Oblique-View UAV Geo-Localization Using a Georeferenced 2D Map"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04930"
tags: ["无人机定位", "斜视影像", "2D地图"]
---

# ObliqueLoc: Continuous Oblique-View UAV Geo-Localization Using a Georeferenced 2D Map

ObliqueLoc仅用带地理参考2D地图从单目序列估计斜视无人机水平位置与航向，ObliqueUAV中位误差3.386米。

[阅读原文](https://arxiv.org/abs/2612.04930)

## 内容

arXiv:2612.04930v1 Announce Type: new
Abstract: Continuous geo-localization of oblique-view UAV imagery is challenging when a reference map provides horizontal coordinates but no landmark elevations. We present ObliqueLoc, a framework that estimates horizontal position and heading from monocular image sequences using a georeferenced 2D map without map-side elevation or a preconstructed 3D reference model. Given calibrated camera intrinsics, pitch and roll, relative height, and an initial geographic prior, ObliqueLoc reconstructs local geometry from overlapping image windows and aligns its horizontal projection with the map to recover metric scale and an initial global trajectory. It then refines horizontal position and heading through bearing constraints that do not require reconstructed landmark depths. An uncertainty-aware temporal estimator connects successive windows, guides map search, and propagates estimates when visual updates are unavailable. We also introduce ObliqueUAV, a real-world benchmark comprising 139 trajectories and 145,166 sampled frames with frame-level reference poses. Experiments on MovingDrone and ObliqueUAV evaluate localization accuracy and output continuity. On ObliqueUAV, the proposed method achieves 100% valid-output coverage and a median horizontal error of 3.386 m. These results support map-referenced localization without map-side elevation, while highlighting limitations in heading accuracy and computational cost.
