---
title: "Streaming Multi-Track Timeline Control for 3D Human Motion Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03873"
tags: ["3D动作生成", "多轨时间线", "流式指令"]
---

# Streaming Multi-Track Timeline Control for 3D Human Motion Generation

提出流式多轨时间线控制方法与TimelineControl，在动作进行中响应新指令，并构建TimelineMotion数据集。

[阅读原文](https://arxiv.org/abs/2610.03873)

## 内容

arXiv:2610.03873v2 Announce Type: replace-cross
Abstract: Text-driven human motion generation has advanced substantially, yet most methods assume instructions are available before synthesis. Interactive applications require responding to new instructions while continuing ongoing actions, such as answering a phone while walking. Existing approaches address streaming generation or simultaneous composition without explicitly combining streaming instruction arrival with independently timed, overlapping actions. We introduce streaming multi-track timeline control and propose TimelineControl to incorporate new instructions alongside ongoing actions. Interval-aware conditioning preserves instruction timing, while causal part-structured representations and part-aware denoising coordinate concurrent actions across body regions. We also construct TimelineMotion, a dataset with overlapping instruction intervals and body-part annotations. Experiments on TimelineMotion and MTT demonstrate improved semantic alignment and temporal adherence over evaluated streaming baselines, including models retrained on the same data. Ablations and human evaluations validate our design, complemented by spatial conditioning and humanoid execution demonstrations. Our code, data and models will become publicly available.
