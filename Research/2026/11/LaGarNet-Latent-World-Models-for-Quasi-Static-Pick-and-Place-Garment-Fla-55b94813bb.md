---
title: "LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37632"
tags: ["LaGarNet", "服装展平", "潜在世界模型"]
---

# LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening

LaGarNet用目标条件循环状态空间模型学习抓放式布料操作潜在动力学，以五分之一参数达到网格规划方法水平。

[阅读原文](https://arxiv.org/abs/2611.37632)

## 内容

arXiv:2611.37632v1 Announce Type: cross
Abstract: Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train. We present a goal-conditioned recurrent state-space model (GC-RSSM) that learns the latent dynamics of pick-and-place garment manipulation. Unlike the velocity- and position-controlled settings in which latent world models are usually studied, high-level pick-and-place is quasi-static: consecutive observations are not temporally continuous, and each transition is a single large deformation. We first show that a latent world model nonetheless learns useful dynamics in this regime; our method LaGarNet matches the state-of-the-art performance of mesh-based continuous planning methods on the difficult task of garment flattening whilst using five times fewer parameters and inferring over an order of magnitude faster. Also trained on our coverage-alignment reward and on our generalisable data collection procedure, LaGarNet produces a single policy that flattens four garment types in both simulation and the real world
