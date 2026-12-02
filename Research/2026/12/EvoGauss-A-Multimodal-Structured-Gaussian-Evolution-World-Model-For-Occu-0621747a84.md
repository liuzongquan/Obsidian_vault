---
title: "EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00716"
tags: ["EvoGauss", "占用预测", "高斯世界模型"]
---

# EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning

提出EvoGauss多模态结构化高斯世界模型，复用感知语义高斯并递归演化几何与语义，Occ3D-nuScenes上达33.54% mIoU。

[阅读原文](https://arxiv.org/abs/2612.00716)

## 内容

arXiv:2612.00716v1 Announce Type: new
Abstract: Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving. Current methods have two limitations: limited perception quality leaves scene initialization incomplete, while the lack of explicit local rigidity constraints permits structural drift during prediction. We propose EvoGauss a multimodal structured Gaussian evolution world model that addresses scene initialization and predictive consistency within a unified framework. EvoGauss reuses semantic Gaussians and encoder features from camera--LiDAR perception, then recurrently evolves scene geometry and semantics together with ego-trajectory prediction. We further design a local consistency training objective that penalizes relative-distance changes within reliable source neighborhoods while allowing common translation and rotation. On Occ3D-nuScenes, EvoGauss achieves state-of-the-art performance among the compared sensor-input world models, with 33.54\% mean mIoU and 57.38\% mean IoU over 1/2/3\,s under camera-mask evaluation at 9.21 FPS on a single RTX 4090.
