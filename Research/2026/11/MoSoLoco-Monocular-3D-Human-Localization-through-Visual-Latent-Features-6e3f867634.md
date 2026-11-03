---
title: "MoSoLoco: Monocular 3D Human Localization through Visual Latent Features and Social Context"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03189"
tags: ["MoSoLoco", "单目3D定位", "视觉隐特征"]
---

# MoSoLoco: Monocular 3D Human Localization through Visual Latent Features and Social Context

MoSoLoco复用姿态检测器视觉特征做单目3D人体定位，JRDB最佳误差降低约23%。

[阅读原文](https://arxiv.org/abs/2611.03189)

## 内容

arXiv:2611.03189v1 Announce Type: new
Abstract: Estimating the metric 3D position of people from a monocular camera is important for robot navigation and motion prediction. Lightweight pose-based localizers are attractive for robotic hardware with limited computational resources because they operate on compact 2D keypoints. However, they typically discard the richer visual representations computed by the pose estimator. We introduce MoSoLoco, a per-frame monocular 3D human localizer that combines the pose detector's internal visual features with the detected 2D skeleton, without requiring an additional RGB or depth encoder. MoSoLoco can further incorporate sparse same-frame multi-person context to refine individual position estimates. Experiments on JRDB and NuScenes show that reusing pose-detector representations improves localization, reducing the best JRDB error by approximately 23 percent relative to the strongest evaluated keypoint-based baseline. A sparse social-interaction module incorporates nearby detections from the same image for further refinement. Controlled trajectory-forecasting experiments show downstream benefits, while the complete pipeline remains suitable for efficient Jetson AGX Xavier inference.
