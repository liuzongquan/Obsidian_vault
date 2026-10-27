---
title: "Deep Learning Warm Starts for Trajectory Optimization on the International Space Station"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.05588"
tags: ["Astrobee", "轨迹优化", "在轨验证"]
---

# Deep Learning Warm Starts for Trajectory Optimization on the International Space Station

在ISS Astrobee上首次演示学习式热启动加速轨迹优化，旋转动力学场景求解迭代减少60%。

[阅读原文](https://arxiv.org/abs/2505.05588)

## 内容

arXiv:2505.05588v4 Announce Type: replace-cross
Abstract: Trajectory optimization is a cornerstone of modern robot autonomy, enabling systems to compute trajectories and controls in real-time while respecting safety and physical constraints. However, it has seen limited usage in spaceflight applications due to its heavy computational demands that exceed the capability of most flight computers. In this work, we provide results on the first in-space demonstration of using machine learning-based warm starts for accelerating trajectory optimization for the Astrobee free-flying robot onboard the International Space Station (ISS). We formulate a data-driven optimal control approach that trains a neural network to learn the structure of the trajectory generation problem being solved using sequential convex programming (SCP). Onboard, this trained neural network predicts solutions for the trajectory generation problem and relies on using the SCP solver to enforce safety constraints for the system. Our trained network reduces the number of solver iterations required for convergence in cases including rotational dynamics by 60% and in cases with obstacles drawn from the training distribution of the warm start model by 50%. This work represents a significant milestone in the use of learning-based control for spaceflight applications and a stepping stone for future advances in the use of machine learning for autonomous guidance, navigation, & control.
