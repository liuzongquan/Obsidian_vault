---
title: "Honey, I Shrunk the Video Model: Ultra-Low-Memory Perception with Tapped Feature Delays"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00818"
tags: ["TaFeDs", "超低内存", "视频理解"]
---

# Honey, I Shrunk the Video Model: Ultra-Low-Memory Perception with Tapped Feature Delays

提出Tapped Feature Delays，在0.5MB内存内为流式视觉模型引入时序信息，比TSM高8.6分。

[阅读原文](https://arxiv.org/abs/2612.00818)

## 内容

arXiv:2612.00818v1 Announce Type: new
Abstract: Embedded vision systems such as AI glasses and micro-robotics require continuous multi-frame video understanding for robust state estimation and decision making. However, deploying temporal vision models on these devices is bottlenecked by extreme memory, power, and latency constraints. To address the strict memory envelopes (< 0.5MB) of such processing units, we introduce Tapped Feature Delays (TaFeDs), a novel architecture that enables single-frame input streaming models to integrate temporal context without the prohibitive activation memory overhead of standard 3D convolutions. Further, we formulate a theoretically-principled cache allocation algorithm (CAA) that distributes temporal lags and channel capacities across the TaFeDs cache under a fixed byte budget. We also provide an interpretability analysis demonstrating that the cache selectively retains task-critical spatial semantics. Operating under identical memory and compute constraints, TaFeDs outperforms our primary efficiency baseline, the Temporal Shift Module (TSM), by a median of 8.6 points across all benchmarks, while achieving the same performance as the heavier temporal convolutional modules with 9x less memory.
