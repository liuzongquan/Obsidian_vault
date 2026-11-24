---
title: "LiquidGazeNet: Towards Event-Based Near-Eye Gaze Estimation under Low-Light Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30392"
tags: ["LiquidGaze", "事件相机", "低光视线"]
---

# LiquidGazeNet: Towards Event-Based Near-Eye Gaze Estimation under Low-Light Conditions

提出LiquidGazeNet，仅用事件相机与LTC循环模块做低光近眼视线估计，跨场景误差2.41度。

[阅读原文](https://arxiv.org/abs/2611.30392)

## 内容

arXiv:2611.30392v1 Announce Type: new
Abstract: Near-eye gaze estimation under low-light nighttime conditions is challenging because the quality and effective temporal resolution of conventional intensity frames can be reduced. This paper presents LiquidGazeNet, an event-only gaze-estimation framework that combines polarity-aware spike-latency encoding with a custom LTC-based recurrent module. Positive- and negative-polarity events are represented in separate channels, while exponentially decayed time surfaces retain per-pixel temporal recency across successive event windows. A shared convolutional encoder extracts spatial features from each window, and a two-layer recurrent module composed of LTC-inspired cells integrates them causally over short temporal sequences. The network is trained using a hybrid objective that combines screen-space coordinate regression with centre-referenced directional consistency. The framework is evaluated on Gaze-FELL under cross-subject and cross-scene protocols and is further assessed through event-representation, temporal-module, window-duration, and computational ablations. LiquidGazeNet achieves mean errors of 3.75 degrees and 2.41 degrees under cross-subject and cross-scene evaluation, respectively. The results indicate that polarity-aware temporal-recency encoding, together with recurrent integration, is effective for event-only gaze estimation under the evaluated low-light nighttime conditions.
