---
title: "Pick, Don't Push: Emotion-Preserving Face Augmentation via Pre-Generation Noise Selection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36943"
tags: ["SAFA", "表情保持", "人脸增强"]
---

# Pick, Don't Push: Emotion-Preserving Face Augmentation via Pre-Generation Noise Selection

SAFA在生成前用源感知噪声选择器挑选噪声，少量生成即保持表情并提升稀缺标签表情识别16.8%。

[阅读原文](https://arxiv.org/abs/2611.36943)

## 内容

arXiv:2611.36943v1 Announce Type: new
Abstract: Rare emotions and subtle expression variations are difficult to collect at scale. Emotion-preserving face augmentation generates multiple emotion-consistent, high-quality, and visually distinct faces from one source image. We find that a frozen conditional generator already produces candidates highly similar to the source emotion representation, and that the effectiveness of a noise vector depends mainly on its interaction with the source. These interactions concentrate in a few directions and are predictable from source representations. We propose Source-Aware Face Augmentation (SAFA), which supervises a noise selector with a complete response matrix to determine source-specific noise sets before generation. Under cross-encoder evaluation, SAFA matches the representation similarity of exhaustive selection with about 6\% of its generations and yields more usable emotion-preserving samples under the same online generation budget. Its samples also improve facial expression recognition with scarce labels by 16.8\% in relative accuracy.
