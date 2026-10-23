---
title: "Qwen-Audio-Jev: A Unified Interface for Audio Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21614"
tags: ["Qwen-Audio-Jev", "决策头", "音频评测"]
---

# Qwen-Audio-Jev: A Unified Interface for Audio Decisions

为Qwen-Audio增加CHOICE/NOUL/SCORE三类决策读出，18个基准上MMAU达78.40%、VoxCeleb1-O达93.76%。

[阅读原文](https://arxiv.org/abs/2610.21614)

## 内容

arXiv:2610.21614v2 Announce Type: replace-cross
Abstract: Large audio language models (LALMs) have made substantial progress in audio understanding. However, autoregressive text generation introduces computational overhead and latency in high-throughput applications that require frequent selection, judgment, and scoring. To address this limitation, we introduce Qwen-Audio-Jev, which augments Qwen-Audio-3.1-ASR-Flash-Next with a dedicated Jev decision head. The model unifies selection, binary judgment, and scoring through three decision primitives: CHOICE, NOUL, and SCORE. Given an audio input, a natural-language question, and an explicit answer specification, Qwen-Audio-Jev directly outputs a task-conditioned probability distribution or a numerical score through typed decision readouts. Evaluation across 18 benchmarks demonstrates the model's effectiveness: CHOICE achieves 78.40 percent accuracy on MMAU and 83.14 percent on MMSU; NOUL achieves 93.76 percent accuracy on the VoxCeleb1-O speaker verification benchmark; and SCORE achieves a normalized mean absolute error of 0.1235 on NISQA overall quality assessment. These results highlight the potential of Qwen-Audio-Jev for efficient audio decision-making in applications such as large-scale audio screening, speaker verification, and automated quality assessment.
