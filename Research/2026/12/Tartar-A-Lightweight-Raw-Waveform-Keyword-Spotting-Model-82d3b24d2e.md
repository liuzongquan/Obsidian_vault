---
title: "Tartar: A Lightweight Raw-Waveform Keyword Spotting Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38733"
tags: ["Tartar", "关键词识别", "FPGA"]
---

# Tartar: A Lightweight Raw-Waveform Keyword Spotting Model

提出Tartar原始波形关键词识别模型，在Google Speech Commands v2达95.93%，FPGA资源显著低于对比模型。

[阅读原文](https://arxiv.org/abs/2611.38733)

## 内容

arXiv:2611.38733v1 Announce Type: cross
Abstract: Keyword spotting (KWS) is a common always-on, machine-learning workload for edge devices. End-to-end models that classify raw waveforms avoid expensive preprocessing, previously shown to be a bottleneck, but lightweight deployment still requires jointly tuning accuracy against both MAC and non-MAC costs. We present Tartar, a raw-waveform KWS model that is 'tunable' with a carefully selected set of architectural parameters, enabling trading accuracy against hardware cost. When evaluating Tartar, we find that non-MAC layers significantly impact the hardware cost. We introduce a lossless compression technique and its hardware implementation that significantly reduces the non-MAC cost. Tartar achieves 95.93% accuracy on the Google Speech Commands Dataset v2 with an implementation of only 4,028 LUTs, 8 DSPs, and 16 BRAMs. Compared against the closest competing KWS model, Tartar uses 7x fewer LUTs and 10x fewer DSPs, while remaining competitive in accuracy.
