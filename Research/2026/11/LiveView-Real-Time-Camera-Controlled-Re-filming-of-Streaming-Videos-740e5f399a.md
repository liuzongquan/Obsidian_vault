---
title: "LiveView: Real-Time Camera-Controlled Re-filming of Streaming Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20461"
tags: ["LiveView", "实时重拍", "流式视频"]
---

# LiveView: Real-Time Camera-Controlled Re-filming of Streaming Videos

用师生蒸馏的因果自回归学生模型实现流式视频实时相机轨迹控制重拍，并保持长时一致性。

[阅读原文](https://arxiv.org/abs/2611.20461)

## 内容

arXiv:2611.20461v1 Announce Type: new
Abstract: Real-time camera-controlled video re-filming aims to synthesize target views from a streaming source video under online user-specified camera trajectories. This task poses two key challenges: maintaining synchronization and content consistency across views, and achieving low-latency rendering with long-horizon stability. Existing approaches are predominantly designed for offline full-sequence processing and rely on bidirectional attention or costly depth-based geometric preprocessing, making them unsuitable for low-latency streaming scenarios. To address these limitations, we develop a teacher-to-student framework that distills a high-fidelity bidirectional re-filming teacher into a few-step causal autoregressive student. We introduce Cross-Frame Injection to interleave each incoming source frame with its synchronized target latent, thereby establishing direct cross-view correspondence and improving content consistency. To ensure stable long-horizon generation, we further propose Shared Relative RoPE, which bounds temporal indices within the pretrained range, and Cycle Streaming Tuning, which exposes the student to extended cyclic trajectories during streaming training. These designs enable low-latency online video re-filming with precise camera control and sustained spatiotemporal consistency over long streaming rollouts.
