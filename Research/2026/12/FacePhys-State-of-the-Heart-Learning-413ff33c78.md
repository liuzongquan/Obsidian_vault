---
title: "FacePhys: State of the Heart Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.06275"
tags: ["FacePhys", "rPPG", "状态空间模型"]
---

# FacePhys: State of the Heart Learning

提出线性时不变状态空间rPPG模型FacePhys，心率误差降低49%，显存3.6MB、单帧9.46ms。

[阅读原文](https://arxiv.org/abs/2512.06275)

## 内容

arXiv:2512.06275v2 Announce Type: replace
Abstract: Vital sign measurement using cameras presents opportunities for comfortable, ubiquitous health monitoring. Remote photoplethysmography (rPPG), a foundational technology, enables cardiac measurement through minute changes in light reflected from the skin. However, practical deployment is limited by the computational constraints of performing analysis on front-end devices and the accuracy degradation of transmitting data through compressive channels that reduce signal quality. We propose a memory efficient rPPG algorithm - FacePhys - built on a Linear Time-Invariant (LTI) state space model with temporal-spatial duality, which resolves the trilemma of model scalability, cross-dataset generalization, and real-time operation. Leveraging a transferable heart state, FacePhys captures subtle periodic variations across video frames through streaming per-frame waveform inference, enabling training on extended video sequences and supporting low-latency operation. FacePhys establishes a new state-of-the-art, with a substantial 49% reduction in heart rate estimation error. Our solution enables streaming waveform inference with a memory footprint of 3.6 MB and per-frame latency of 9.46 ms -- surpassing existing methods by 83% to 99%. The model and real-time demo are available at GitHub and facephys.com.
