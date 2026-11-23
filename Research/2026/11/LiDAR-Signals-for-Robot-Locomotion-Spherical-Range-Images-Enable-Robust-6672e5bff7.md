---
title: "LiDAR Signals for Robot Locomotion: Spherical Range Images Enable Robust Sim-to-Real Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27223"
tags: ["LiDAR", "球形距离图像", "足式机器人"]
---

# LiDAR Signals for Robot Locomotion: Spherical Range Images Enable Robust Sim-to-Real Transfer

论文提出LiDAR感知管线，在仿真中复现真实雷达角采样并用统一球形距离图像编码，实现无需教师蒸馏的足式机器人sim-to-real迁移。

[阅读原文](https://arxiv.org/abs/2611.27223)

## 内容

arXiv:2611.27223v1 Announce Type: new
Abstract: Existing legged-locomotion systems commonly rely on depth images or online elevation maps. However, depth-based policies suffer from perceptual sim-to-real discrepancies due to imperfect depth sensor modeling, while map-based approaches are vulnerable to drift and misalignment. LiDAR offers direct measurements of the surrounding geometry, but raw LiDAR scans lack a compact, structured representation for high-frequency control. We propose a LiDAR perception pipeline that maintains perceptual consistency across simulation and reality through sensing- and representation-level alignment. At the sensor level, we recover frame-wise angular sampling patterns from the physical LiDAR and replay them in simulation with GPU ray casting. At the representation level, simulated and real returns undergo the same spherical range image encoding, yielding a fixed-size policy observation for end-to-end training and direct deployment without teacher--student distillation, online elevation mapping, or adaptation. Experiments show that our range-image policies achieve stronger sim-to-real transfer than depth- and elevation-map-based baselines, while ablations confirm the importance of the proposed sensing components. More visualizations and real-world videos are available at the \href{https://lidar-img.github.io/}
