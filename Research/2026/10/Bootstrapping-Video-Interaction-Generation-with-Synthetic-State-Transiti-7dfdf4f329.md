---
title: "Bootstrapping Video Interaction Generation with Synthetic State Transitions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.01039"
tags: ["视频交互生成", "状态引导采样", "合成数据"]
---

# Bootstrapping Video Interaction Generation with Synthetic State Transitions

用图像编辑模型生成起止状态图作为锚点，配合状态引导采样构建可控交互视频数据集，微调后显著提升物理交互生成合理性。

[阅读原文](https://arxiv.org/abs/2610.01039)

## 内容

arXiv:2610.01039v2 Announce Type: replace
Abstract: While recent video generative models can synthesize high-fidelity videos, they struggle to portray plausible physical interactions and the resulting state transitions, a critical bottleneck for applications in robotics and VR/AR. To address this, we introduce a framework to generate a scalable synthetic dataset of controllable interactions. Our pipeline leverages a structured taxonomy and state-of-the-art image editing models to create explicit `start' and `end' state images, which serve as visual anchors for the interaction. To generate a seamless video utilizing these anchors, we propose State-Guided Sampling (SGS), a novel sampling technique that mitigates artifacts common in naive conditional generation. Furthermore, we develop and validate a new automated evaluation system that aligns with human judgments to ensure data quality. Experiments show that fine-tuning a base model on our dataset significantly enhances its ability to generate plausible interactions.
