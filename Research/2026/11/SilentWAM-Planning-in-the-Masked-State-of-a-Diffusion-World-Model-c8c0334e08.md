---
title: "SilentWAM: Planning in the Masked State of a Diffusion World Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29125"
tags: ["SilentWAM", "世界行动模型", "NAVSIM"]
---

# SilentWAM: Planning in the Masked State of a Diffusion World Model

提出SilentWAM，直接读取被掩码未来token的隐状态做规划而不解码未来帧，NAVSIM v1达92.0 PDMS、延迟60.3ms。

[阅读原文](https://arxiv.org/abs/2611.29125)

## 内容

arXiv:2611.29125v1 Announce Type: new
Abstract: World-action models learn from future prediction, but accessing their future representations directly at test time can require costly frame generation. Methods that generate future frames before planning incur additional forward passes, while future co-training methods omit explicit future predictions at inference. We introduce \method, a planner that reads the hidden states of masked future tokens without decoding future frames. We pretrain MMaDA-Parallel-M on driving video using frame-level masked world modeling, which predicts a masked suffix of future frames and explicitly includes inputs with all future frames masked. Learned planning queries attend to these masked positions and the observed context, and a continuous head predicts the trajectory in the same forward pass. With a single front camera, \method reaches 92.0 PDMS on NAVSIM v1 and 89.3 EPDMS on NAVSIM v2, with an end-to-end latency of 60.3\,ms.
