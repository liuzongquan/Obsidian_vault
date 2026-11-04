---
title: "Biologically Inspired Predictive Gating Signed-Dyadic Coding for Mandarin Keyword Spotting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41381"
tags: ["脉冲神经网络", "关键词识别", "预测门控"]
---

# Biologically Inspired Predictive Gating Signed-Dyadic Coding for Mandarin Keyword Spotting

提出预测门控符号二进编码接口，仅传输超阈值残差事件，中文关键词识别达90%并减少33.87% SRAM读取。

[阅读原文](https://arxiv.org/abs/2610.41381)

## 内容

arXiv:2610.41381v2 Announce Type: replace-cross
Abstract: In continuous spiking keyword spotting, temporally correlated acoustic frames can repeatedly trigger memory access and neural computation at a dense input interface, even when hidden activity is sparse. Predictive processing and sensory adaptation suggest retaining predictable input locally and responding selectively to deviations. Inspired by this mechanism, we propose Predictive Gating Signed-Dyadic Coding (PG). PG maintains a local prediction for each input channel and transmits an event only when the residual exceeds a learned threshold. Each event carries a sign and a finite power-of-two magnitude, and the receiver reconstructs it with fixed-point shifts and additions. In Mandarin keyword spotting, INPUT-PG reaches 90.00% accuracy while reducing mean SRAM reads by 33.87% and inference cycles by 32.77%. PG provides a hardware interface for research on low-power continuous speech processing and event-based sensory systems.
