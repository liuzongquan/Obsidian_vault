---
title: "CauSyncVLA: Causal Latent World Modeling for Asynchronous Robot Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25667"
tags: ["CauSyncVLA", "潜世界模型", "异步控制"]
---

# CauSyncVLA: Causal Latent World Modeling for Asynchronous Robot Control

提出异步双系统控制器CauSyncVLA，LIBERO-10成功率93.8%，推理吞吐提升5.04倍。

[阅读原文](https://arxiv.org/abs/2611.25667)

## 内容

arXiv:2611.25667v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) policies must react while visual inference is still running. Overlapping computation and execution reduces waiting, yet leaves perceptual memory stale and successive action chunks disconnected. We present CauSyncVLA, an asynchronous dual-system controller that aligns perceptual-memory prediction and trajectory correction with actual robot execution. Rather than forecasting pixels or physical states, a Causal Latent World Model predicts current perceptual memory from delayed visual anchors and executed state-action history, supervised through action-sensitive distillation to retain the frozen expert's control response. Conditioned on this updated memory, Predictive Flow Warm-Starting (PFWS) aligns the unexecuted action horizon for single-step flow correction without extra training. On LIBERO-10, CauSyncVLA reaches 93.8% success at 5.04$\times$ inference throughput, improving closed-loop robustness and robot motion smoothness.
