---
title: "PhysSkin++: Real-Time and Generalizable Physics-Based Animation via Self-Supervised Neural Skinning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26067"
tags: ["PhysSkin++", "神经蒙皮", "实时物理动画"]
---

# PhysSkin++: Real-Time and Generalizable Physics-Based Animation via Self-Supervised Neural Skinning

论文提出PhysSkin++自监督神经蒙皮场自编码器，无需逐物体训练即可跨形状实时物理动画并支持网格、点云与3D高斯。

[阅读原文](https://arxiv.org/abs/2610.26067)

## 内容

arXiv:2610.26067v1 Announce Type: new
Abstract: Generalizing real-time physics-based animation across diverse 3D shapes and spatial discretizations remains challenging. In this paper, we introduce PhysSkin++, a physics-informed framework that learns continuous neural skinning fields from static geometries to construct compact deformation subspaces. Specifically, we propose a Neural Skinning Fields Autoencoder that predicts shape-dependent deformation subspaces without per-object network training. To learn these subspaces without simulation trajectories, we develop a Physics-Informed Self-Supervised Learning strategy that combines skinning-field normalization with conflict-aware gradient correction, stabilizing joint optimization under physical and orthogonality constraints. The learned representation supports efficient reduced dynamics with user control and contact interactions, together with direct animation binding to meshes, point clouds, and 3D Gaussians. For prescribed rig animation, we further introduce a self-supervised complementarity objective to learn complementary elastic responses without enforcing complementarity constraints at runtime. Experiments demonstrate cross-shape generalization of the learned skinning fields, real-time reduced simulation, and applications to controllable, collision-aware, and rig-complementary animation.
