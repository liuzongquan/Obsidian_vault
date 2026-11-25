---
title: "BendGS: Observation-Conditioned Gaussian Self-Modeling for Continuum Robots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31844"
tags: ["BendGS", "连续体机器人", "高斯自建模"]
---

# BendGS: Observation-Conditioned Gaussian Self-Modeling for Continuum Robots

提出BendGS用观测估计虚拟骨架驱动高斯形变，预测连续体机器人下一状态。

[阅读原文](https://arxiv.org/abs/2611.31844)

## 内容

arXiv:2611.31844v1 Announce Type: cross
Abstract: Visual self-models learn from images how a robot moves under motor commands. Continuum robots need them even more, as they bend continuously without measured joint angles or fixed link geometry. Existing continuum self-models predict point clouds, image-space curves, or future images, but not the next 3D shape, appearance, and tip pose together from an observed body. 3D Gaussians offer a renderable representation of shape and appearance, yet articulated Gaussian self-models rely on joint angles to drive deformation. In this work, we propose BendGS, which uses a virtual backbone estimated from observation to drive command-conditioned Gaussian deformation, enabling next-state prediction for continuum robots without measured joint angles. In Gaussian modeling, a feed-forward network reconstructs the robot as 3D Gaussians from multi-view images, and the backbone, a chain of coordinate frames, is fitted to back-projected depth points to estimate the bending state. In transition, a network predicts its change under a relative motor command to deform the bound Gaussians. The deformed Gaussians render the next images and the 3D shape, and the distal frame gives the tip pose. Training losses use RGB-D images and masks, without bending or tip labels. On simulated and real robots, BendGS achieves the lowest Chamfer distance, best image quality, and lowest tip errors among the compared methods.
