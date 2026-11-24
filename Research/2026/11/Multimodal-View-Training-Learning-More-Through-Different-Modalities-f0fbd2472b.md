---
title: "Multimodal View Training: Learning More Through Different Modalities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30165"
tags: ["MVT", "多模态视图", "知识编辑"]
---

# Multimodal View Training: Learning More Through Different Modalities

MVT将同一信息以文本、语音和图像多视图训练，问答召回提升15.2点、遗忘质量提升40.7点。

[阅读原文](https://arxiv.org/abs/2611.30165)

## 内容

arXiv:2611.30165v1 Announce Type: new
Abstract: Can a language model learn more from the same information simply by encountering it in different forms? We answer this in the affirmative by introducing Multimodal View Training (MVT), a simple training approach that presents identical information through text, speech, and images, without requiring new facts or supervision. Starting from a text sample, MVT generates corresponding audio and rendered-text image views, and trains a multimodal language model to produce the same target output across all three views. To further bring these benefits to text-only large language models (LLMs), we train lightweight connector modules to pretrained audio and vision encoders, allowing the LLM to learn from multimodal inputs while retaining its text-only architecture at inference. Across question answering, machine unlearning, and knowledge editing, adaptive MVT improves QA recall by +15.2 percentage points, forget quality by +40.7 points, and editing generality by +25.2 points over text-only training. Combining MVT with standard augmentation further improves QA and editing generality. Our theoretical analysis illustrates how training across modalities can shift weight updates toward shared factual content and reduce their reliance on features specific to each view.
