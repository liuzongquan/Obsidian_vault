---
title: "DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40556"
tags: ["DriveRender", "驾驶场景NVS", "1-4步去噪"]
---

# DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes

提出DriveRender，用点云几何条件与分阶段蒸馏实现1-4步去噪的驾驶场景新视角合成。

[阅读原文](https://arxiv.org/abs/2611.40556)

## 内容

arXiv:2611.40556v1 Announce Type: new
Abstract: Novel-view synthesis (NVS) empowers realistic simulation along alternative camera trajectories in autonomous driving. However, 3DGS approaches continue to struggle with per-scene parameter estimation and restricted visibility under large viewpoint variations. While video diffusion priors offer a promising alternative, the iterative denoising incurs substantial computational costs, and autoregressive generation can lead to accumulating appearance drift over long sequences. In this paper, we present DriveRender, a geometry-grounded generative rendering framework for efficient and continuous driving NVS. Our core insight is that explicit geometric conditioning from point-cloud projections strictly constrains scene structure, allowing aggressive denoising step reduction without sacrificing fidelity. Built upon a coverage-aware warping strategy and a staged distillation pipeline, our framework preserves long-horizon temporal coherence with minimal inference steps. Extensive experiments on diverse driving datasets demonstrate that DriveRender achieves high-quality, temporally consistent novel-trajectory synthesis in only 1--4 denoising steps, unlocking efficient data generation for autonomous driving simulation.
