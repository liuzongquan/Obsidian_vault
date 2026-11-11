---
title: "Elastic-WAM: Adaptive Spatiotemporal Imagination for Efficient Robot Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14257"
tags: ["Elastic-WAM", "世界动作模型", "自适应计算"]
---

# Elastic-WAM: Adaptive Spatiotemporal Imagination for Efficient Robot Control

提出Elastic-WAM，按任务与状态自适应分配世界模型时空细化计算，降低机器人控制推理延迟。

[阅读原文](https://arxiv.org/abs/2611.14257)

## 内容

arXiv:2611.14257v1 Announce Type: cross
Abstract: World-Action Models improve robot control by predicting future visual dynamics, but iterative video denoising incurs substantial inference overhead. Recent approaches reduce this cost through partial future denoising, yet typically rely on fixed refinement budgets. Our empirical observations reveal that preferred refinement depths vary across tasks and states, while different future regions exhibit varying relevance to action generation. Motivated by these findings, we propose Elastic-WAM, which adaptively allocates world refinement computation across temporal denoising time and spatial future space. A unified spatiotemporal refinement demand field governs when to stop world refinement, how far to advance each denoising step, and which regions to refresh. We parameterize this field with a shared temporal basis and spatial amplitudes, and learn it through a three-stage action-grounded supervised procedure. At inference, the learned field guides recurrent sparse world refinement to improve task success while reducing inference overhead. Evaluations across diverse simulation benchmarks and real-world long-horizon manipulation demonstrate state-of-the-art control performance with reduced inference latency.
