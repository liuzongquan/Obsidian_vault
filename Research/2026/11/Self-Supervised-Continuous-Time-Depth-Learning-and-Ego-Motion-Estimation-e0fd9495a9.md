---
title: "Self-Supervised Continuous-Time Depth Learning and Ego-Motion Estimation from Asynchronous Events"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27509"
tags: ["事件相机", "自监督深度", "自运动估计"]
---

# Self-Supervised Continuous-Time Depth Learning and Ego-Motion Estimation from Asynchronous Events

提出事件相机连续时间自监督深度与自运动估计，在MVSEC多数序列优于基线。

[阅读原文](https://arxiv.org/abs/2611.27509)

## 内容

arXiv:2611.27509v2 Announce Type: replace-cross
Abstract: Event cameras register brightness changes pixel by pixel with microsecond precision, whereas the dense depth that could supervise them is costly to acquire and exists only at isolated instants. Condensing the stream into frames eases learning, but at the expense of the very timing that sets event sensing apart. We propose a self-supervised approach in which each event is assigned its own depth in continuous time, and the camera motion is recovered from the same observations. Supervision arises from geometry: lifted into 3D by its predicted depth and displaced by the camera motion at the instant it fired, an event should coincide with others produced by the same edge, so any misalignment exposes an error in depth or motion. Differentiable rendering then turns these per-event estimates into dense depth maps at target times within each window, faithful to the events behind them. On MVSEC, the approach outperforms prior event-only self-supervised methods in most sequences and depth ranges, with the widest margins at night, and recovers camera rotation more accurately than an earlier unsupervised event-based method. Ablations isolate the roles of local spatiotemporal context, the temporal backbone, and the alignment objective. These results position motion-compensated event alignment as a principled source of supervision for continuous-time depth and ego-motion estimation.
