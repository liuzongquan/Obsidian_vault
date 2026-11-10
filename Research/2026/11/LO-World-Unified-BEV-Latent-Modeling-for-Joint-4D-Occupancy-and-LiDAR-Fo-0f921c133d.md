---
title: "LO-World: Unified BEV Latent Modeling for Joint 4D Occupancy and LiDAR Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11912"
tags: ["LO-World", "4D占据", "LiDAR预测"]
---

# LO-World: Unified BEV Latent Modeling for Joint 4D Occupancy and LiDAR Forecasting

LO-World在共享BEV隐空间联合预测占据与LiDAR，占据IoU提升10.9%、Chamfer距离降30.1%，单张RTX 4090超25FPS。

[阅读原文](https://arxiv.org/abs/2611.11912)

## 内容

arXiv:2611.11912v1 Announce Type: cross
Abstract: LiDAR point clouds and 3D semantic occupancy represent two distinct modalities capturing fine-grained metric geometry and dense volumetric semantics, respectively, holding natural potential for mutual complementarity. However, existing world models typically forecast these modalities independently or cascade them heuristically, missing the opportunity for reciprocal cross-modal regularization. To address this, we propose \textbf{LO-World}, a unified 4D world model that forecasts both modalities within a shared BEV latent space. This single-stream formulation enables dense semantics and metric geometry to mutually reinforce each other, while eliminating multi-pipeline redundancy. Specifically, LO-World couples an efficient hybrid range-voxel autoencoder with a flow-matching generator that caches historical context to reduce iterative sampling latency. Extensive experiments demonstrate that LO-World outperforms prior state-of-the-art baselines, improving occupancy forecasting IoU by 10.9% and reducing LiDAR Chamfer Distance by 30.1%. Meanwhile, it sustains a real-time throughput exceeding $25$~FPS on a single RTX 4090. Our code is available at https://github.com/lzzzzzm/LO-World.
