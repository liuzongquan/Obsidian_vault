---
title: "Accelerating Rectified Flow Models via Trajectory-Aware Caching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16789"
tags: ["TACache", "轨迹感知缓存", "流模型加速"]
---

# Accelerating Rectified Flow Models via Trajectory-Aware Caching

提出免训练加速框架TACache，正交分解速度加速度做跳步补偿，文生图提速4.11倍、文生视频2.11倍。

[阅读原文](https://arxiv.org/abs/2605.16789)

## 内容

arXiv:2605.16789v2 Announce Type: replace
Abstract: Diffusion and rectified flow (RF) models generate high-fidelity images and videos, but their iterative velocity-field evaluations are computationally expensive. Existing caching methods accelerate sampling by skipping timesteps, yet their coarse approximations introduce accumulated errors over long skip intervals and degrade quality under aggressive acceleration. We propose TACache (Trajectory-Aware Cache), a training-free acceleration framework following a skip-then-compensate paradigm. TACache performs an orthogonal decomposition of discrete velocity acceleration along the RF trajectory into a parallel component and an orthogonal residual, isolating the magnitude and directional sources of per-step approximation error. The framework operates in two stages: offline, cumulative variation thresholds on the magnitude and direction indicators yield the skip schedule and bound how far each skip interval may extend; online, at each skipped step the offline statistics are combined with the sample's historical orthogonal direction to reconstruct the skipped velocity without additional model evaluations. Main comparisons on BAGEL, FLUX.1-dev, and Wan2.1-1.3B show that TACache achieves up to $4.11\times$ speedup on text-to-image generation and $2.11\times$ speedup on text-to-video generation, with consistent improvements over prior cache-based methods on most quality metrics. Our code is available at https://github.com/XiaoLiu1237/TACache.
