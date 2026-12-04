---
title: "GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06251"
tags: ["GlimpseBC", "扫视策略", "行为克隆"]
---

# GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations

提出GlimpseBC在硬像素约束下联合学习看哪里与做什么，训练用可微裁剪、推理用硬裁剪，在RoboMimic与Push-T上以更低计算量接近全帧策略。

[阅读原文](https://arxiv.org/abs/2612.06251)

## 内容

arXiv:2612.06251v1 Announce Type: new
Abstract: Visual policies often process entire camera frames at every step, despite only small regions being relevant to control. In this paper, we study behavioral cloning subject to a hard pixel constraint. We introduce GlimpseBC, a simple learning algorithm in which a model jointly learns where to look and what to do from offline global view trajectories. Our model uses a differentiable crop to learn where to look from full-frame trajectories during training and a hard crop during inference, ensuring that it cannot access full-frame observations. On RoboMimic and Push-T, our models are competitive with full-frame policies (with comparable architecture) while reducing the computational cost in both training and inference. We additionally use the LIBERO-Spatial benchmark to study where narrow glimpses struggle. Code is available at https://github.com/ijay-narang/GlimpseBC.
