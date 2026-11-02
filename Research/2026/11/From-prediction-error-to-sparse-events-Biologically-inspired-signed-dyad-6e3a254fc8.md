---
title: "From prediction error to sparse events: Biologically inspired signed-dyadic coding for Mandarin keyword spotting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41381"
tags: ["脉冲关键词识别", "预测编码", "SRAM读取"]
---

# From prediction error to sparse events: Biologically inspired signed-dyadic coding for Mandarin keyword spotting

提出预测式符号二进编码，仅在残差超阈值时发事件，中文关键词识别达90.00%且SRAM读取减少33.87%。

[阅读原文](https://arxiv.org/abs/2610.41381)

## 内容

arXiv:2610.41381v1 Announce Type: cross
Abstract: In continuous spiking keyword spotting, temporally correlated acoustic frames can repeatedly trigger memory access and neural computation at a dense input interface, even when hidden activity is sparse. Predictive processing and sensory adaptation suggest retaining predictable input locally and responding selectively to deviations. Inspired by this mechanism, we propose Predictive Signed-Dyadic Coding (PG). PG maintains a local prediction for each input channel and transmits an event only when the residual exceeds a learned threshold. Each event carries a sign and a finite power-of-two magnitude, and the receiver reconstructs it with fixed-point shifts and additions. In Mandarin keyword spotting, INPUT-PG reaches 90.00% accuracy while reducing mean SRAM reads by 33.87% and inference cycles by 32.77%. PG provides a hardware interface for research on low-power continuous speech processing and event-based sensory systems.
