---
title: "GALA: Geometry-Aware Language Model for Controllable Object Arrangement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28280"
tags: ["GALA", "点云感知", "物体摆放"]
---

# GALA: Geometry-Aware Language Model for Controllable Object Arrangement

提出几何感知语言模型GALA，用显式点云感知自回归预测物体6D位姿以支持支撑与容纳等精细摆放约束，并配合规划-摆放-验证的多阶段智能体流程生成场景。

[阅读原文](https://arxiv.org/abs/2610.28280)

## 内容

arXiv:2610.28280v1 Announce Type: cross
Abstract: Reasoning about fine-grained placement constraints, such as support and containment, is essential for realistic 3D scene creation. It remains a significant challenge for existing methods that rely on simplified object representations like oriented bounding box (OBB), which are blind to the detailed geometry. To address this limitation, we introduce GALA, a geometry-aware language model with explicit point cloud perception for controllable object placement. Our model performs autoregressively by predicting the 6D pose of one target object at a time conditioned on the scene context and placement instruction. We utilize a two-stage training strategy: the first stage aligns geometric and textual modalities through pretraining tasks, and the second stage fine-tunes the model for placement. To facilitate this task, we also curate a multi-source scene dataset covering diverse room types and fine-grained furniture arrangements, which will be open-sourced for community benefit. Experiments on our benchmark show our model significantly outperforms baselines without explicit geometric reasoning. We further develop a multi-stage plan-place-verify agent pipeline that uses the model for text-driven scene generation. Project Page: https://xccelephant.github.io/paper/gala/
