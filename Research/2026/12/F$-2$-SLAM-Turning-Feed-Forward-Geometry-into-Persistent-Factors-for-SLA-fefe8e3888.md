---
title: "F$^2$ SLAM: Turning Feed-Forward Geometry into Persistent Factors for SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05207"
tags: ["F2 SLAM", "前馈几何", "SLAM"]
---

# F$^2$ SLAM: Turning Feed-Forward Geometry into Persistent Factors for SLAM

提出F2 SLAM，把前馈3D几何预测转成持久SLAM因子图中的目标权重测量，在多个基准上取得最佳或竞争力轨迹精度。

[阅读原文](https://arxiv.org/abs/2610.05207)

## 内容

arXiv:2610.05207v2 Announce Type: replace
Abstract: Feed-forward 3D models provide multi-view geometric predictions, while online simultaneous localization and mapping (SLAM) primarily relies on local measurements. Existing combinations often align or fuse feed-forward predictions after inference, rather than representing them as measurements in the persistent SLAM graph. We present F$^2$ SLAM, which instead converts feed-forward geometry directly into optimization-native target-weight measurements attached to a persistent dense factor graph. A high-frequency stream maintains local tracking constraints and graph connectivity, while a low-frequency stream uses multi-view context to selectively refresh measurements on existing edges after a state-consistency check. Both streams constrain the same poses, inverse depths, and camera intrinsics through a single dense bundle adjustment. Extensive experiments show that F$^2$ SLAM achieves the best average trajectory accuracy on three of the four benchmarks in the uncalibrated setting and competitive trajectory accuracy with known calibration on indoor benchmarks, alongside improved dense reconstruction.
