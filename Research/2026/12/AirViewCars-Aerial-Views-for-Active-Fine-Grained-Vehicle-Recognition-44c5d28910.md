---
title: "AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05439"
tags: ["AirViewCars", "无人机视角", "车辆识别"]
---

# AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition

发布AirViewCars多视角航拍车辆数据集，并提出强化学习主动视角选择框架提升细粒度识别。

[阅读原文](https://arxiv.org/abs/2612.05439)

## 内容

arXiv:2612.05439v1 Announce Type: new
Abstract: Fine-grained vehicle recognition has largely been studied from ground-level views, while vision systems for future three-dimensional traffic will need to recognize vehicles from a wider range of viewpoints. From the air, the visible parts, projected shape, and scale of fine details change, so cues that distinguish models on the ground may no longer be reliable. To study this shift, we introduce \datasetname, a multi-view dataset of parked ground vehicles photographed by a drone at varying elevation angles and flight altitudes. It provides vehicle crops with brand and model labels and links views of the same car to vehicle-relative camera positions. Spatial maps of recognition accuracy show that informative viewing regions can differ even between models of the same brand. This motivates a reinforcement learning framework for active recognition on recorded views. In replay, a shared recognizer combines the acquired images, and a policy uses its predictions and the supplied camera positions to select a viewpoint before its image is revealed. We evaluate accuracy as a function of view count and estimated acquisition time, including travel and capture. Learned selection improves accuracy over random acquisition, especially when only a few views are available. Brand-specific adaptation further improves recognition as observations accumulate. The dataset, analysis, and framework provide a basis for studying how drones can gather discriminative aerial evidence within a limited observation budget.
