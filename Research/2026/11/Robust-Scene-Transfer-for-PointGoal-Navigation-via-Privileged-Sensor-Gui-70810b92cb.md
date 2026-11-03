---
title: "Robust Scene Transfer for PointGoal Navigation via Privileged Sensor Guided Contrastive Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05506"
tags: ["PointGoal导航", "特权传感器", "对比学习"]
---

# Robust Scene Transfer for PointGoal Navigation via Privileged Sensor Guided Contrastive Learning

提出用LiDAR引导的对比学习预训练视觉编码器，提升PointGoal导航的跨场景迁移能力。

[阅读原文](https://arxiv.org/abs/2606.05506)

## 内容

arXiv:2606.05506v4 Announce Type: replace
Abstract: We propose a sensor-guided adaptive contrastive learning framework for visual representation learning in PointGoal navigation. During training, privileged LiDAR sensing guides the contrastive objective through a geometry-aware similarity metric and adaptive temperature scaling, encouraging visual embeddings to capture navigation-relevant structure rather than scene-specific appearance. The resulting encoder is pretrained independently, frozen, and used as the perceptual backbone for reinforcement learning, decoupling representation learning from policy optimization. We further introduce a cross-stage domain mismatch between representation pretraining and policy learning to suppress environment-specific shortcuts and promote reliance on task-relevant features.
Extensive experiments in high-fidelity simulation demonstrate that our approach significantly improves policy-level scene transfer across diverse indoor and outdoor environments. At deployment, the agent relies only on monocular RGB observations together with standard task-related inputs such as goal position and proprioceptive signals, without access to LiDAR or other privileged sensors. Our method outperforms large pretrained vision models and standard contrastive baselines under severe appearance and semantic shifts. We also release a multimodal dataset to support future research on privileged-guided visual representation learning for navigation. The code is available at:
