---
title: "eSharp: Diffusion-based Sharp Monocular Metric Event-to-Depth Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08731"
tags: ["eSharp", "事件相机", "单目深度"]
---

# eSharp: Diffusion-based Sharp Monocular Metric Event-to-Depth Estimation

eSharp复用扩散先验，用事件相机做单目度量深度估计，并借跨模态蒸馏生成稠密伪标签训练。

[阅读原文](https://arxiv.org/abs/2611.08731)

## 内容

arXiv:2611.08731v1 Announce Type: new
Abstract: Depth perception is fundamental for autonomous navigation, industrial inspection, and mixed-reality systems. It often operates under strict constraints on power and form factor. In such cases, monocular depth estimation (MDE) is often used. Even as recent advances continue to improve monocular depth quality, conventional frame-based MDE systems remain challenged by fast motion and high-dynamic-range scenes. This work introduces eSharp, an MDE framework that addresses these problems using an event camera. eSharp repurposes pretrained diffusion priors for event-only MDE and produces accurate metric depth with unparalleled sharpness on real data. Real-world event datasets provide only sparse LiDAR depth maps for ground-truth supervision, making dense prediction challenging. We address this limitation through cross-modal distillation, using LiDAR-calibrated dense pseudo-labels generated from a spatially co-registered frame camera to train eSharp. Experiments show that eSharp outperforms prior event-to-depth baselines in both metric-depth accuracy and spatial fidelity, establishing diffusion models as a promising foundation for event-driven 3D perception.
