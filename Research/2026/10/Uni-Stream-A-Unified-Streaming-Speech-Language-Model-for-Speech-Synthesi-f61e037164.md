---
title: "Uni-Stream: A Unified Streaming Speech Language Model for Speech Synthesis and Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32187"
tags: ["Uni-Stream", "流式语音", "语音合成识别"]
---

# Uni-Stream: A Unified Streaming Speech Language Model for Speech Synthesis and Recognition

提出统一流式语音语言模型同时支持识别与合成，并分析语音与文本位于不同潜在特征空间。

[阅读原文](https://arxiv.org/abs/2610.32187)

## 内容

arXiv:2610.32187v1 Announce Type: cross
Abstract: Unified streaming speech language models aim to support speech recognition and synthesis within a single model, enabling real-time human-computer interaction. However, jointly supporting these two directions of speech-text conversion while preserving task-specific performance remains challenging. We propose Uni-Stream, a unified streaming speech language model built on compact pretrained speech models. Uni-Stream processes interleaved text and speech in a streaming format and achieves performance comparable to task-specific models through two-stage training. We also develop a data annotation pipeline for streaming training and will publicly release the generated transcriptions and word-level timestamps. We further examine Uni-Stream's representations across tasks and modalities and find that speech and text residence in distinct latent feature space even when trained in a unified model architecture, while representations within each modality become more task-dependent in later layers.
