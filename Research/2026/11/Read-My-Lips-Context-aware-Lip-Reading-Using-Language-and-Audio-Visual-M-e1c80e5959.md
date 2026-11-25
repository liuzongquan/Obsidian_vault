---
title: "Read My Lips: Context-aware Lip Reading Using Language and Audio-Visual Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33117"
tags: ["唇语识别", "音视频生成", "语言模型"]
---

# Read My Lips: Context-aware Lip Reading Using Language and Audio-Visual Models

提出RML，融合唇读器、语言模型与音视频生成模型，在音频缺失、强干扰和视觉证据差时重建语音。

[阅读原文](https://arxiv.org/abs/2611.33117)

## 内容

arXiv:2611.33117v1 Announce Type: cross
Abstract: Real-world speech is often partially observable: audio may be missing or corrupted by noise and competing speakers, while the speaker's lips remain visible. Recovering speech requires combining what can be heard, seen, and inferred from context. We introduce RML (Read My Lips), a collaborative method combining a lip reader, a language model, and an audio-visual generative model. The lip reader provides articulation hypotheses, the language model uses context to resolve ambiguous or missing words, and the audio-visual generator reconstructs synchronized speech while preserving speaker identity. Since source reliability varies, RML generates multiple reconstructions and uses the available evidence to favor the most reliable ones. This allows RML to handle missing audio, strong interference, and poor visual evidence without manually defined thresholds. Quantitative and qualitative experiments across these conditions show the benefit of combining visual, acoustic, and linguistic signals.
