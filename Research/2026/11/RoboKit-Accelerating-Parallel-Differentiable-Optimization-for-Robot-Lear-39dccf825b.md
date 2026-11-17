---
title: "RoboKit: Accelerating Parallel Differentiable Optimization for Robot Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20185"
tags: ["RoboKit", "可微优化", "并行仿真"]
---

# RoboKit: Accelerating Parallel Differentiable Optimization for Robot Learning

发布并行可微优化工具包RoboKit，多任务上比专用基线快2-60倍，蒸馏策略推理快9-240倍。

[阅读原文](https://arxiv.org/abs/2611.20185)

## 内容

arXiv:2611.20185v1 Announce Type: cross
Abstract: We present RoboKit, a high-performance, general-purpose toolkit for parallel differentiable optimization in robotics, built on three principles: (i) Performance and flexibility: GPU-parallel multi-seed solvers pair sampling with versatile optimizers, running 2-60$\times$ faster than task-specific baselines across seven tasks; (ii) Geometry, rendering and physics: hybrid and coarse-to-fine representations accelerate collision, differentiable rendering and simulation, optimizing 4096 grasps in 2.97 s; (iii) Integration with learning: costs are differentiable and simulation is parallel, so RoboKit both distills optimization into policies and trains RL; distilled policies run 9-240$\times$ faster at comparable accuracy, and RL reaches a GPU baseline's scores up to 2.1$\times$ sooner on the same simulator.
