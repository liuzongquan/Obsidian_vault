---
title: "Understanding Personalization Gains in Whisper ASR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17019"
tags: ["Whisper", "LoRA", "语音识别个性化"]
---

# Understanding Personalization Gains in Whisper ASR

比较零样本Whisper、池化LoRA与分组LoRA，发现增益集中在困难数据集，池化LoRA常与分组适配相当甚至更优。

[阅读原文](https://arxiv.org/abs/2610.17019)

## 内容

arXiv:2610.17019v2 Announce Type: replace
Abstract: Whisper-style ASR models provide strong zero-shot transcription, but their residual errors are not evenly distributed across datasets, recording conditions, and metadata-based groups. We study when lightweight low-rank adaptation (LoRA) improves Whisper and whether observed gains require group-specific adapters. Across Common Voice, LibriSpeech, and VoxPopuli, we compare zero-shot Whisper, pooled LoRA, and group-specific LoRA under matched within-group splits. We find that adaptation is not uniformly beneficial: gains are concentrated in difficult Common Voice groups, are consistent on VoxPopuli, and largely disappear on low-error LibriSpeech. Crucially, pooled LoRA often matches, and sometimes clearly outperforms, group-specific LoRA. Gains over zero-shot should therefore be tested against matched pooled adaptation before being interpreted as evidence of personalization.
