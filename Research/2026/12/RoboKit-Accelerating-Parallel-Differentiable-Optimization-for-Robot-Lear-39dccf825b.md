---
title: "RoboKit: Accelerating Parallel Differentiable Optimization for Robot Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20185"
tags: ["RoboKit", "可微优化", "GPU并行"]
---

# RoboKit: Accelerating Parallel Differentiable Optimization for Robot Learning

发布机器人并行可微优化工具箱RoboKit，比现有基线提速2-60倍，2.97秒内优化4096个抓取。

[阅读原文](https://arxiv.org/abs/2611.20185)

## 内容

arXiv:2611.20185v2 Announce Type: replace-cross
Abstract: We present RoboKit, a high-performance, general-purpose toolkit for parallel differentiable optimization in robotics tasks, from inverse kinematics to simulation-based MPC. Its design follows three principles. (i) Performance and flexibility: it implements GPU-parallel optimizers from first-order to sampling-based methods, together with composable cost terms for different tasks. With well-tuned engineering, it outperforms existing baselines with 2-60$\times$ speedups. (ii) Geometry, rendering and physics: it goes beyond kinematics to geometry, rendering and simulation, and accelerates them with hybrid and coarse-to-fine representations. For example, with hybrid geometry it optimizes 4096 grasps in 2.97 s. (iii) Integration with learning: with GPU-parallel simulation and differentiable cost terms, it supports policy distillation and reinforcement learning. The distilled policies run up to 240$\times$ faster than optimization at comparable accuracy.
