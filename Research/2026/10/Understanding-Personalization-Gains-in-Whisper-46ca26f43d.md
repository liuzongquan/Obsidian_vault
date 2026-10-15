---
title: "Understanding Personalization Gains in Whisper"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17019"
tags: ["Whisper", "LoRA适配", "个性化增益"]
---

# Understanding Personalization Gains in Whisper

研究Whisper的低秩适配增益来源，发现增益集中在困难Common Voice分组，且池化LoRA常可媲美甚至超过分组专属LoRA。

[阅读原文](https://arxiv.org/abs/2610.17019)

## 内容

arXiv:2610.17019v1 Announce Type: new
Abstract: Whisper-style ASR models provide strong zero-shot transcription, but their residual errors are not evenly distributed across datasets, recording conditions, and metadata-based groups. We study when lightweight low-rank adaptation (LoRA) improves Whisper and whether observed gains require group-specific adapters. Across Common Voice, LibriSpeech, and VoxPopuli, we compare zero-shot Whisper, pooled LoRA, and group-specific LoRA under matched within-group splits. We find that adaptation is not uniformly beneficial: gains are concentrated in difficult Common Voice groups, are consistent on VoxPopuli, and largely disappear on low-error LibriSpeech. Crucially, pooled LoRA often matches, and sometimes clearly outperforms, group-specific LoRA. Gains over zero-shot should therefore be tested against matched pooled adaptation before being interpreted as evidence of personalization.
