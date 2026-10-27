---
title: "Learning Action-Conditional and Object-Centric Gaussian Splatting World Models for Rigid Objects"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.01950"
tags: ["MRO-GWM", "高斯世界模型", "刚体动力学"]
---

# Learning Action-Conditional and Object-Centric Gaussian Splatting World Models for Rigid Objects

提出物体中心高斯世界模型MRO-GWM，用时空Transformer由历史高斯与未来动作预测刚体运动，并用于模型预测控制。

[阅读原文](https://arxiv.org/abs/2606.01950)

## 内容

arXiv:2606.01950v2 Announce Type: replace-cross
Abstract: World models enable intelligent agents to predict the consequences of their actions on the environment. In this paper, we propose Multi Rigid Object Gaussian World Model (MRO-GWM), a novel model that learns action-conditional dynamics of rigid objects in 3D. Using object-centric Gaussians, we can represent arbitrary object shapes and multi-object scenes. We develop a novel temporal-spatial transformer architecture that predicts future rigid body motion from a history of object Gaussians and future actions. Objects are represented by Gaussians in an object-centric frame, which allows to describe object motion as a rigid body transformation. Our model is trained on reconstructions from multiple viewpoints, which requires the model to also handle partial observations of objects due to occlusions. We analyze prediction performance of our approach on synthetic datasets composed of typical household objects with multi-object dynamics and interactions by a robot end effector. We also evaluate our model in model-predictive control for non-prehensile manipulation in simulation and for image-based tracking and prediction of object motion in simulated and real-world scenes.
