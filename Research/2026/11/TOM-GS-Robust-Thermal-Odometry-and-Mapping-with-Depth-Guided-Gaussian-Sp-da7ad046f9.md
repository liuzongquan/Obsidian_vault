---
title: "TOM-GS: Robust Thermal Odometry and Mapping with Depth-Guided Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.07493"
tags: ["TOM-GS", "热成像SLAM", "高斯泼溅"]
---

# TOM-GS: Robust Thermal Odometry and Mapping with Depth-Guided Gaussian Splatting

结合单目深度先验与深度引导3D高斯泼溅，实现稠密热红外里程计与重建。

[阅读原文](https://arxiv.org/abs/2602.07493)

## 内容

arXiv:2602.07493v3 Announce Type: replace
Abstract: Thermal infrared cameras offer robustness to darkness, smoke, and illumination changes, making them attractive for robotic deployment in visually degraded environments. However, most existing thermal SLAM systems are geometric and produce sparse maps, while recent learning-based odometry and neural mapping methods are primarily developed for RGB imagery.
We present TOM-GS, a monocular thermal odometry and mapping system that integrates learning-based dense tracking with depth-guided 3D Gaussian Splatting for dense reconstruction. Monocular depth priors are used to stabilize thermal odometry and supervise Gaussian geometry, improving scale consistency and robustness in low-texture scenes.
Experiments on the RRXIO and VIVID benchmarks show that learned thermal odometry outperforms classical geometric pipelines and that thermal sensing provides improved robustness over RGB under degraded illumination. Furthermore, Gaussian Splatting enables high-quality dense thermal reconstruction in challenging environments.
