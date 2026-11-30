---
title: "J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35165"
tags: ["J3PA", "点云自监督", "LiDAR"]
---

# J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds

提出J3PA，用稀疏可变形注意力构建无泄漏预测器，J3PA-1B线性探测超SSL与监督PTv3。

[阅读原文](https://arxiv.org/abs/2611.35165)

## 内容

arXiv:2611.35165v1 Announce Type: cross
Abstract: Learning versatile representations from unlabelled LiDAR point clouds is crucial for systems that perceive and interact with physical environments. While joint-embedding predictive architectures (JEPAs) have had great success in images and video, prior work on self-supervised learning (SSL) for point clouds has largely focused on invariance-based methods. We address positional information leakage when adapting JEPA for point clouds and introduce a sparse deformable attention layer to build a leakage-free predictor. To improve SSL at scale, we modify existing convolution-transformer hybrid encoder architectures into a pure transformer and train it on a combined corpus of outdoor point clouds. The resulting model, J3PA (Joint 3D-embedding Predictive Architecture), learns robust representations only from raw unlabeled point clouds without other modalities. Our largest model, J3PA-1B, is distilled into two variants, Large and Small with approximately 135M and 42M parameters respectively. Under linear probing, J3PA-1B markedly outperforms state of the art SSL methods and a fully supervised PTv3 across a large set of tasks and datasets, including a dataset unseen during training. We introduce a distillation procedure parametric in the voxel size to obtain models that are highly adaptable to different inference budgets and environments. Our models and training code are publicly released as LiDAR foundation models for autonomous driving. We believe our findings motivate predictive SSL as a viable path towards general foundation models for all point clouds.
