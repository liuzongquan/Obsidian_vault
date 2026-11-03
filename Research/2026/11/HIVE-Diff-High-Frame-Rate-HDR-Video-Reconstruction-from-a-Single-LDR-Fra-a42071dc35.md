---
title: "HIVE-Diff: High Frame Rate HDR Video Reconstruction from a Single LDR Frame and Events"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03465"
tags: ["HIVE-Diff", "事件相机", "HDR视频重建"]
---

# HIVE-Diff: High Frame Rate HDR Video Reconstruction from a Single LDR Frame and Events

HIVE-Diff以单帧LDR与事件流经事件条件视频扩散重建高帧率HDR视频，并用蒸馏适配真实数据。

[阅读原文](https://arxiv.org/abs/2611.03465)

## 内容

arXiv:2611.03465v1 Announce Type: cross
Abstract: High frame rate HDR video is important in applications such as autonomous driving and scientific imaging, where rapid motion and extreme illumination often occur simultaneously. Conventional frame cameras face a trade-off between temporal resolution and dynamic range, while event cameras provide complementary high-speed brightness-change measurements over a wide illumination range. These properties have motivated event-based HDR reconstruction, with existing methods broadly following event-only and hybrid event-frame paradigms. Event-only HDR reconstruction, however, suffers from brightness and color drift due to the lack of absolute intensity references. Hybrid event-frame methods alleviate this ambiguity using low-dynamic-range (LDR) frames as anchors, but most perform one-to-one HDR reconstruction at available LDR timestamps. In this work, we investigate single-reference HDR temporal expansion, reconstructing N HDR frames from one LDR reference and events instead of N aligned LDR observations. We develop HIVE-Diff, an event-conditioned video diffusion framework that decomposes the task into event-guided temporal generation and HDR content completion. Because paired real HDR-event data are scarce, we train on synthetic data and adapt the model to real event domains using LDR-event sequences as proxy supervision with teacher-student distillation. Experiments on synthetic and multiple real-world datasets demonstrate strong reconstruction quality and robust real-data adaptation.
