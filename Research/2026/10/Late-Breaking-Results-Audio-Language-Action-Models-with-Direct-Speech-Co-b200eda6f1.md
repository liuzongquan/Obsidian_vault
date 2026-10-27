---
title: "Late Breaking Results: Audio-Language-Action Models with Direct Speech Conditioning for Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33866"
tags: ["Speech-π0.5", "语音控制机械臂", "VLA"]
---

# Late Breaking Results: Audio-Language-Action Models with Direct Speech Conditioning for Robotic Manipulation

让原始语音帧直接映射为电机指令、跳过ASR，响应延迟降至三分之一并泛化到未见口音。

[阅读原文](https://arxiv.org/abs/2610.33866)

## 内容

arXiv:2610.33866v1 Announce Type: new
Abstract: Vision-language-action (VLA) models enable robots to follow instructions in typed text, limiting broader deployment in natural speech. The traditional solution by prepending a speech recognition before VLA to convert speech into texts would incur additional latency and propagate errors. To address this, we present Speech-$\pi\_{0.5}$, which maps raw speech directly to motor commands without explicit textual transcriptions. Specifically, built on $\pi\_{0.5}$, we use a cross-modal projection to convert voice frames directly into audio tokens with significant response latency reduction. To further improve the accuracy, we adopt split LoRA adaptation with dedicated audio and task adapters, under a two-stage training. Speech-$\pi\_{0.5}$ achieves $3\times$ lower response latency than ASR pipeline while maintaining competitive task success on LIBERO, and generalizes robustly to unseen accents where a single adapter degrades significantly.
