---
title: "Event-Based Optical Flow Constraint via Time-Sliced Plane Fitting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01960"
tags: ["事件相机", "光流约束", "时间切片平面拟合"]
---

# Event-Based Optical Flow Constraint via Time-Sliced Plane Fitting

将平面近似沿时间轴扩展，构建事件相机光流约束以建模速度时变，提升光流估计精度。

[阅读原文](https://arxiv.org/abs/2611.01960)

## 内容

arXiv:2611.01960v1 Announce Type: new
Abstract: Event-based optical flow estimation using spatiotemporal planar approximation inherently assumes constant velocity and tends to average out temporal velocity variations. In this paper, we propose a flow estimation method that extends this planar approximation along the temporal axis. The resulting event-based optical flow constraint allows existing variational optical flow formulations to model temporal motion variation. Specifically, we partition the space-time volume into sub-intervals and apply a two-step planar approximation to track object edges consistently. Moreover, a spatial compensation mechanism and a temporal regularization term are incorporated to compensate for edge displacements and temporally stabilize the flow estimation, respectively. The experimental results show that modeling temporal motion variation improves flow estimation accuracy over conventional methods.
