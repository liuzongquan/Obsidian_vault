---
title: "GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32335"
tags: ["GOLD-SLAM", "高斯泼溅", "全景SLAM"]
---

# GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM

论文提出全景高斯泼溅激光雷达深度SLAM系统GOLD-SLAM，平均PSNR提升5.56-9.10dB，并发布WHOLE数据集。

[阅读原文](https://arxiv.org/abs/2611.32335)

## 内容

arXiv:2611.32335v2 Announce Type: replace
Abstract: Panoramic cameras capture nearly the entire spherical field of view in a single frame. However, the mismatch between this panoramic coverage and the field of view of LiDAR poses a substantial challenge for panoramic Gaussian splatting SLAM that relies on LiDAR depth priors. We introduce GOLD-SLAM, a Gaussian-splatting Omnidirectional LiDAR-Depth SLAM system that combines high-quality rendering with accurate geometric reconstruction. It performs tracking and mapping in the spherical domain and uses tracked visual features in regions without LiDAR coverage to improve pose estimation. To address insufficient coverage of newly observed surfaces and floating artifacts during incremental mapping, we introduce Depth-Aware Map Extension and Pruning (DAEP). To enable broader evaluation, we collect a new dataset, WHOLE, using a UAV platform across Weak-geometry, High-dynamic, Omnidirectional, Low-light, and Easy scenarios. Extensive experiments on public benchmarks and WHOLE demonstrate competitive rendering quality and improved geometric accuracy relative to perspective systems. Compared with existing panoramic baselines, GOLD-SLAM improves mean PSNR by 5.56-9.10 dB and reduces mean Depth-L1 by 71.9-83.9%. To assess deployment feasibility on resource-constrained platforms such as UAVs, we evaluate an embedded configuration of GOLD-SLAM on a Jetson Orin NX (16 GB), demonstrating online operation at the cost of reconstruction quality.
