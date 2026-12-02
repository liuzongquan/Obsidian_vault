---
title: "Convolutional Dynamic Rotary Positional Encoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00675"
tags: ["CD-RoPE", "语音识别", "位置编码"]
---

# Convolutional Dynamic Rotary Positional Encoding

提出卷积动态RoPE，用局部声学上下文调制旋转位置索引，在LibriSpeech上降低WER。

[阅读原文](https://arxiv.org/abs/2612.00675)

## 内容

arXiv:2612.00675v1 Announce Type: cross
Abstract: Rotary Position Embedding (RoPE) is a strong alternative to relative positional encoding in modern automatic speech recognition (ASR) encoder models. However, its discrete, uniformly-spaced chronological index is misaligned with the continuous, semantic nature of speech features. We propose Convolutional Dynamic RoPE (CD-RoPE), a dynamic positional encoding complementing Branchformer's attention path by warping the rotary temporal index conditioned on local acoustic context via a lightweight depthwise-separable convolution. Additive position modulation preserves RoPE's harmonic structure, enabling continuous input-dependent shifts. CD-RoPE achieves consistent WER improvements over RelPos on Branchformer across all LibriSpeech test sets with 2.2M fewer parameters. Targeted robustness evaluation on Speech Robust Bench (SRB) confirms that CD-RoPE's advantage is strongest under temporal perturbations, validating the temporal warping mechanism.
