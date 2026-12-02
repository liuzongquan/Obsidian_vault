---
title: "DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40556"
tags: ["驾驶场景", "生成式渲染", "新视角合成"]
---

# DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes

提出DriveRender以点云几何约束自回归生成，1-4步去噪即可合成驾驶新视角视频。

[阅读原文](https://arxiv.org/abs/2611.40556)

## 内容

arXiv:2611.40556v2 Announce Type: replace
Abstract: Novel-view synthesis (NVS) empowers realistic simulation along alternative camera trajectories in autonomous driving. However, 3DGS approaches continue to struggle with per-scene parameter estimation and restricted visibility under large viewpoint variations. While video diffusion priors offer a promising alternative, the iterative denoising incurs substantial computational costs, and autoregressive generation can lead to accumulating appearance drift over long sequences. In this paper, we present DriveRender, a geometry-grounded generative rendering framework for efficient and continuous driving NVS. Our core insight is that explicit geometric conditioning from point-cloud projections strictly constrains scene structure, allowing aggressive denoising step reduction without sacrificing fidelity. Built upon a coverage-aware warping strategy and a staged distillation pipeline, our framework preserves long-horizon temporal coherence with minimal inference steps. Extensive experiments on diverse driving datasets demonstrate that DriveRender achieves high-quality, temporally consistent novel-trajectory synthesis in only 1--4 denoising steps, unlocking efficient data generation for autonomous driving simulation.
