---
title: "Qwen-Audio-Jev: A Unified Interface for Audio Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21614"
tags: ["Qwen-Audio-Jev", "音频决策", "决策头"]
---

# Qwen-Audio-Jev: A Unified Interface for Audio Decisions

提出为预训练音频大模型增加Jev决策头的Qwen-Audio-Jev，统一选择、判断与打分三类决策，MMAU准确率79.23%，并支持流式。

[阅读原文](https://arxiv.org/abs/2610.21614)

## 内容

arXiv:2610.21614v3 Announce Type: replace-cross
Abstract: Large audio language models (LALMs) have made substantial progress in audio understanding. However, autoregressive text generation introduces computational overhead and latency in high-throughput applications that require frequent selection, judgment, and scoring. To address this limitation, we introduce Qwen-Audio-Jev in two variants: Qwen-Audio-3.1-Jev for high-accuracy audio decisions and Qwen-Audio-3.1-Jev-Tiny for resource-efficient complete-clip and streaming decisions. Both augment pretrained LALMs with a dedicated Jev decision head and unify selection, binary judgment, and scoring through three decision primitives: Choice, Noul, and Score. Given a natural-language question and answer specification followed by the audio and a decision token, Qwen-Audio-Jev directly outputs a task-conditioned probability distribution or a numerical score through typed decision readouts. Evaluation across 32 dataset-task configurations characterizes Qwen-Audio-3.1-Jev: Choice achieves 79.23% accuracy on MMAU and 82.38% on MMSU; Noul achieves 94.20% accuracy on the VoxCeleb1-O speaker verification benchmark; and Score achieves a normalized mean absolute error of 0.1110 on NISQA overall quality assessment. We also implement streaming support in Qwen-Audio-3.1-Jev-Tiny, enabling successive decision readouts as audio arrives.
