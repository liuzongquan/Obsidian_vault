---
title: "Detect Then Refine: Image-Derived Geometry for LiDAR Map Updating"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00927"
tags: ["LiDAR地图更新", "图像几何", "SceneEditedV2"]
---

# Detect Then Refine: Image-Derived Geometry for LiDAR Map Updating

提出先检测变化再细化的框架，用图像派生几何更新城市级LiDAR点云地图，并在SceneEditedV2上系统评测，降低绝对与形状误差。

[阅读原文](https://arxiv.org/abs/2612.00927)

## 内容

arXiv:2612.00927v1 Announce Type: new
Abstract: City-scale LiDAR point-cloud maps are widely deployed in autonomous driving and urban planning, yet they decay as the world changes. Buildings are constructed, demolished, or remodeled. Keeping them current by re-surveying with LiDAR is accurate but costly, and thus updates occur only at low frequency. Cameras offer a complementary, high-frequency signal: 2D images are cheap and ubiquitous, and feed-forward image-to-3D predictors have advanced rapidly, making image-derived geometry an increasingly viable proxy for LiDAR, though still a noisier one. We frame camera-driven map maintenance as coupled change detection and change-object refinement, which raises an ordering question: refine image-derived points to LiDAR-grade quality and then detect change, or detect change first and refine the changed region only? We first characterize the gap between image-derived and LiDAR geometry, separating absolute pose error from relative shape error, and show that refinement is needed for existing image-derived geometry methods. We then compare optimization-based and learned refinement of the change-object points isolated by 3D change detection. We present the first systematic evaluation of image-derived geometry for LiDAR map updating, benchmarking on the SceneEditedV2 dataset, where our refinement reduces both $P\_{95}$ absolute error and relative shape error on VGGT-derived geometry from 1.521\,m to 1.231\,m and from 0.530\,m to 0.313\,m, respectively. Our source code is available at: https://github.com/ChadLin9596/SceneUpdate-Detect-Then-Refine.
