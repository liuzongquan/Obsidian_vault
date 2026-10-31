---
title: "Turbo4DGen: Ultra-Fast Acceleration for 4D Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.29572"
tags: ["Turbo4DGen", "4D生成", "注意力缓存"]
---

# Turbo4DGen: Ultra-Fast Acceleration for 4D Generation

用时空缓存、语义感知剪枝与SCM旁路调度加速4D生成，平均9.7倍加速且无质量损失。

[阅读原文](https://arxiv.org/abs/2603.29572)

## 内容

arXiv:2603.29572v2 Announce Type: replace-cross
Abstract: 4D generation, or dynamic 3D content generation, integrates spatial, temporal, and view dimensions to model realistic dynamic scenes, playing a foundational role in advancing world models and physical AI. However, maintaining long-chain consistency across both frames and viewpoints through the unique spatio-camera-motion (SCM) attention mechanism introduces substantial computational and memory overhead, often leading to out-of-memory (OOM) failures and prohibitive generation times. To address these challenges, we propose Turbo4DGen, an ultra-fast acceleration framework for diffusion-based multi-view 4D content generation. Turbo4DGen introduces a spatiotemporal cache mechanism that persistently reuses intermediate attention across denoising steps, combined with dynamically semantic-aware attention pruning and an adaptive SCM chain bypass scheduler, to drastically reduce redundant SCM attention computation. Our experimental results show that Turbo4DGen achieves an average 9.7$\times$ speedup without quality degradation on the ObjaverseDy and Consistent4D datasets. To the best of our knowledge, Turbo4DGen is the first dedicated acceleration framework for 4D generation.
