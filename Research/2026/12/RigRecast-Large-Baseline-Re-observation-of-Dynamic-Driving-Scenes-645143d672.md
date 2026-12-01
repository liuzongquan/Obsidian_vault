---
title: "RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39573"
tags: ["RigRecast", "动态驾驶场景", "4D高斯"]
---

# RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes

提出RigRecast在投影前将车辆和关节人体合成到共享4D高斯世界，支持大基线新相机下动态驾驶场景再观察。

[阅读原文](https://arxiv.org/abs/2611.39573)

## 内容

arXiv:2611.39573v1 Announce Type: new
Abstract: Re-observing a recorded drive requires vehicles and pedestrians to retain their shape, motion, and spatial relationships under new cameras. Large viewpoint changes expose incomplete actor surfaces and distorted background geometry that weaken the renders used to guide video generation. We present RigRecast, which completes geometry before projection by composing vehicles and articulated humans into a shared 4D Gaussian world from a calibrated source video, masks, and global 3D tracks and boxes restricted to source-observed actors. Equal-volume spherical static Gaussians suppress directional stretching in target-view renders, which guide a Camera-Conditioned Appearance Refiner to recover appearance through source-video context and paired camera rays, with cross-camera supervision connecting appearance to target geometry. On 196 held-out clips, our annotation-assisted system
