---
title: "Learning Dual-Continuous-Time Schedules for Diffusion Caching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37710"
tags: ["扩散缓存", "双时间线", "强化学习"]
---

# Learning Dual-Continuous-Time Schedules for Diffusion Caching

将扩散缓存调度建模为双连续时间优化，用强化学习联合学习计算与复用时间线。

[阅读原文](https://arxiv.org/abs/2611.37710)

## 内容

arXiv:2611.37710v1 Announce Type: new
Abstract: Diffusion models generate high-quality data through an iterative denoising process, but the sequential computations incur substantial inference latency. Feature caching addresses this problem by reusing earlier features to approximate later ones, thus significantly accelerating generation. However, existing feature caching methods typically either make binary decisions at each timestep about whether to reuse cached features or adjust computation times while keeping the operation order fixed. Their limitations include insensitivity to trajectory geometry and the propagation of local approximation errors during feature reuse. To address these limitations, we propose to reformulate cache scheduling as a dual-continuous-time optimization problem, with two separate timelines. One timeline determines when to compute features, while the other determines when to reuse previously computed features, inspired by fast- and slow-varying denoising dynamics, respectively. We then merge these two timelines into a unified sampling schedule. More concretely, we train a stochastic policy via reinforcement learning to learn the positions on both timelines jointly, guided by global generation feedback. On SD3 Medium and SD3.5 Large with zero- and first-order caching at two computation budgets, our method outperforms four strong baselines in reference-based LPIPS and SSIM across all eight settings, while achieving 1.33-2.62$\times$ speedups over full computation. Further trajectory analysis shows that the learned schedules reduce mean cumulative step-weighted local error by 14.7%-79.4%.
