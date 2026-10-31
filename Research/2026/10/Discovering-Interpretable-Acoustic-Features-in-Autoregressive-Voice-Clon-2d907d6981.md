---
title: "Discovering Interpretable Acoustic Features in Autoregressive Voice-Cloning TTS Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40505"
tags: ["语音克隆TTS", "稀疏自编码器", "可解释性"]
---

# Discovering Interpretable Acoustic Features in Autoregressive Voice-Cloning TTS Models

用SAE、PCA与随机方向探测Qwen3-TTS等模型的声学特征，发现音高、能量、口音等概念只部分可探测可操控。

[阅读原文](https://arxiv.org/abs/2610.40505)

## 内容

arXiv:2610.40505v1 Announce Type: cross
Abstract: Voice-cloning TTS models synthesize an unseen speaker's voice from brief speech prompts, but it remains unclear which acoustic properties they represent and use. We introduce a feature-based interpretability framework for autoregressive voice-cloning TTS models, analyzing features from sparse autoencoders (SAEs), PCA, and random directions via sparse probing, steering, and quantitative auto-interpretability. We focus on Qwen3-TTS and extend probing and steering to $5$ additional models to test generalization across architectures. These models encode concepts like pitch, energy, noise, and accent, but sparse prediction and steering are effective only for some concepts. Strong probing does not always translate to steering or vice-versa. SAEs are useful for sparse probing of human-labelled concepts and novel-concept discovery, while PCA is competitive for dense probing and steering. Auto-interpretability finds $684$ automatically validated SAE features in Qwen3-TTS covering speaker clusters, speaking style, and recording conditions beyond known concepts. Overall, we perform a comprehensive interpretability study of autoregressive voice-cloning TTS models.
