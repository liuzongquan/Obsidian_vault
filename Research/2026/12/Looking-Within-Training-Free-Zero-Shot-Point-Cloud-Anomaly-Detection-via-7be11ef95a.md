---
title: "Looking Within: Training-Free Zero-Shot Point Cloud Anomaly Detection via Affine Self-Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40547"
tags: ["ASM", "点云异常检测", "免训练零样本"]
---

# Looking Within: Training-Free Zero-Shot Point Cloud Anomaly Detection via Affine Self-Modeling

提出ASM，用单物体局部低秩仿射自建模做免训练零样本点云异常检测。

[阅读原文](https://arxiv.org/abs/2611.40547)

## 内容

arXiv:2611.40547v1 Announce Type: new
Abstract: Point cloud anomaly detection aims to identify geometric defects in three-dimensional objects. Detecting anomalies from a single test point cloud remains challenging when normal reference objects, additional test instances, and text prompts are unavailable. We propose Affine Self-Modeling (ASM), a training-free zero-shot method for point cloud anomaly detection. ASM aims to detect anomalies by examining the object's own properties. In feature space, we construct a query-specific low-rank affine model from the mean and dominant variation directions of similar regions within the same object. The affine residual measures each query's departure from this locally supported variation, providing scores for point-level localization and object-level detection. ASM enables efficient single-object inference without task-specific training or external references. Extensive experiments on Real3D-AD, Anomaly-ShapeNet, and IEC3D-AD demonstrate that ASM achieves superior performance in training-free 3D anomaly detection.
