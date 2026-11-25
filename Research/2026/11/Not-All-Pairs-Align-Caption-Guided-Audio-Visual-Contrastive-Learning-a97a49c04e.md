---
title: "Not All Pairs Align: Caption-Guided Audio-Visual Contrastive Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32399"
tags: ["CGAAL", "音视频检索", "对比学习"]
---

# Not All Pairs Align: Caption-Guided Audio-Visual Contrastive Learning

用模态专属描述估计音视频语义一致度并加权正样本，在三个对比基线上一致提升检索表现。

[阅读原文](https://arxiv.org/abs/2611.32399)

## 内容

arXiv:2611.32399v1 Announce Type: cross
Abstract: We address the problem of learning audio-visual representations from co-occurring modalities. Multimodal contrastive learning typically assumes that paired observations provide shared views of the same underlying information. While this may be true for datasets collected in constrained environments, it does not always hold. For instance, co-occurring audio and visual signals can differ substantially in their content due to off-screen sounds. Nevertheless, standard contrastive objectives treat all paired samples as equally aligned. In this work, we propose Caption Guided Alignment Aware Loss (CGAAL), a model-agnostic objective that leverages modality-specific captions to estimate semantic agreement between audio and video. CGAAL uses these agreement scores to weight the contribution of each positive pair. A warm-up period and gradual thresholding strategy progressively introduce this alignment-aware training signal. We demonstrate the generality of CGAAL by applying it to three contrastive baselines, consistently improving their performance on audio-visual retrieval.
