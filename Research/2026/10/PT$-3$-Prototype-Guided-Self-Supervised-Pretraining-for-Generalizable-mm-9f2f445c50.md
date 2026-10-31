---
title: "PT$^3$: Prototype-Guided Self-Supervised Pretraining for Generalizable mmWave Human Point Cloud Representation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38551"
tags: ["PT3", "毫米波点云", "自监督预训练"]
---

# PT$^3$: Prototype-Guided Self-Supervised Pretraining for Generalizable mmWave Human Point Cloud Representation

PT3用原型引导的自监督预训练学习毫米波人体点云表征，冻结编码器可迁移到动作分类和姿态估计等任务。

[阅读原文](https://arxiv.org/abs/2610.38551)

## 内容

arXiv:2610.38551v1 Announce Type: new
Abstract: Multi-source millimeter-wave (mmWave) observations offer an opportunity to learn human representations reusable across sensing tasks. However, sparse detections and multipath effects make these observations unstable, challenging existing point cloud pretraining methods. We propose PT$^3$, a prototype-guided self-supervised pretraining framework for mmWave human point clouds. PT$^3$ represents local states in spatial regions as sparse compositions of shared prototypes and learns their temporal evolution through autoregressive prediction. Observation consistency further stabilizes representations under radar perturbations. After pretraining on unlabeled sequences from multiple sources, the same frozen encoder supports action classification, dense point generation, joint pose estimation, and future motion prediction on datasets not used for pretraining. Across these tasks, PT$^3$ outperforms the compared pretraining baselines and achieves competitive or superior performance to task-specific models.
