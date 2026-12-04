---
title: "Reflex: Serving Interactive World Models in Real Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05223"
tags: ["Reflex", "世界模型服务", "实时推理"]
---

# Reflex: Serving Interactive World Models in Real Time

提出Reflex服务系统，在32卡H800上服务14B交互式世界模型，首块时长降44.0%、卡顿比降66.3%。

[阅读原文](https://arxiv.org/abs/2612.05223)

## 内容

arXiv:2612.05223v1 Announce Type: cross
Abstract: Interactive world models generate continuous video conditioned on live user controls, requiring fast session startup, stall-free playback, and low action-to-display latency. Serving these workloads faces two coupled challenges: dynamic session arrivals require activating additional workers without delaying initial playback, while generating video ahead to build a playback buffer and share GPUs leaves unplayed frames vulnerable to invalidation when user controls change. To meet these requirements, we present Reflex, a serving system that couples elastic runtime execution with real-time session and chunk scheduling. At the runtime level, Reflex provisions new workers via parallel peer-GPU RDMA weight transfers and a local all-gather, supports stage-boundary pause and in-place KV rollback when controls change, and enables low-overhead GPU borrowing through a three-step sequence-parallel transition that immediately expands KV-independent computation, prepares the expanded KV layout in the background, and writes back only incremental KV updates upon scale-down. At the scheduling level, Reflex routes arriving sessions between active and newly starting workers to minimize first-chunk completion time, and schedules stage-level GPU borrowing across a rolling lookahead window to sustain continuous playback and accelerate urgent action responses. Evaluated on a 32-GPU H800 cluster with LingBot-World 2.0 (14B), Reflex reduces time to first chunk by up to 44.0%, playback stall ratio by up to 66.3%, and time to action by up to 65.3%, while improving the continuity index by up to 30.5% over state-of-the-art baselines.
