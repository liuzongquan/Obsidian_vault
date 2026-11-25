---
title: "PhysSkin++: Generalizable Self-Supervised Neural Skinning for Real-Time Interactive Physics-Based Animation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26067"
tags: ["PhysSkin++", "神经蒙皮", "实时物理动画"]
---

# PhysSkin++: Generalizable Self-Supervised Neural Skinning for Real-Time Interactive Physics-Based Animation

提出PhysSkin++，用物理自监督学习连续神经蒙皮场，实现跨形状跨离散化的实时可交互物理动画。

[阅读原文](https://arxiv.org/abs/2610.26067)

## 内容

arXiv:2610.26067v2 Announce Type: replace
Abstract: Generalizing real-time physics-based animation across diverse 3D shapes and spatial discretizations remains challenging. In this paper, we introduce PhysSkin++, a physics-informed framework that learns continuous neural skinning fields from static geometries to construct compact deformation subspaces. Specifically, we propose a Neural Skinning Fields Autoencoder that predicts shape-dependent deformation subspaces without per-object network training. To learn these subspaces without simulation trajectories, we develop a Physics-Informed Self-Supervised Learning strategy that combines skinning-field normalization with conflict-aware gradient correction, stabilizing joint optimization under physical and orthogonality constraints. The learned representation supports efficient reduced dynamics with user control and contact interactions, together with direct animation binding to meshes, point clouds, and 3D Gaussians. For prescribed rig animation, we further introduce a self-supervised complementarity objective to learn complementary elastic responses without enforcing complementarity constraints at runtime. Experiments demonstrate cross-shape generalization of the learned skinning fields, real-time reduced simulation, and applications to controllable, collision-aware, and rig-complementary animation.
