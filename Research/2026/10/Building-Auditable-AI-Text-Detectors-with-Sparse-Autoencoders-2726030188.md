---
title: "Building Auditable AI Text Detectors with Sparse Autoencoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30006"
tags: ["稀疏自编码器", "AI文本检测", "可解释"]
---

# Building Auditable AI Text Detectors with Sparse Autoencoders

在检测器残差流上训练稀疏自编码器提取人类可读概念，分类器分布外表现优于神经与文体基线。

[阅读原文](https://arxiv.org/abs/2610.30006)

## 内容

arXiv:2610.30006v1 Announce Type: cross
Abstract: AI-generated text detectors are increasingly deployed in consequential settings---peer review, education, admissions, journalism, and content moderation---where their outputs directly affect individuals. Yet the strongest detectors are fine-tuned neural classifiers whose decisions are opaque, while transparent alternatives (stylometric and linguistic-feature classifiers) underperform them by wide margins. We present a pipeline that converts a fine-tuned neural detector into a classifier that operates on human-readable concepts. We accomplish this by training sparse autoencoders (SAEs) directly on a detector's residual stream, assigning auto-interpretation labels to each SAE feature, and retaining only features whose generated descriptions pass a global fidelity threshold. We then train a lightweight classifier on just the interpretable features. We find that our SAEs recover latent concepts that correspond to highly specific and predictive linguistic "tells" of AI-generated text. Classifiers built on these extracted features are not only highly interpretable but exhibit stronger performance on out-of-distribution texts than either neural or stylometric alternatives.
