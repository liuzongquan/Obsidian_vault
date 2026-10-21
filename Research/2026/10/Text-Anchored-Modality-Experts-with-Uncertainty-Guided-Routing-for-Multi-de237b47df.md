---
title: "Text-Anchored Modality Experts with Uncertainty-Guided Routing for Multimodal Sentiment Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27571"
tags: ["TAME", "多模态情感分析", "不确定性路由"]
---

# Text-Anchored Modality Experts with Uncertainty-Guided Routing for Multimodal Sentiment Analysis

提出文本锚定的模态专家框架TAME，用不确定性引导路由融合非语言信号，参数最多减少78.7%。

[阅读原文](https://arxiv.org/abs/2610.27571)

## 内容

arXiv:2610.27571v1 Announce Type: new
Abstract: Multimodal sentiment analysis (MSA) aims to understand user-generated videos by integrating multiple modalities. Existing methods often treat modalities as symmetric, overlooking the fact that language provides a dominant semantic prior while nonverbal signals are complementary and noise-prone. To address this, we propose a Text-Anchored Modality Experts with Uncertainty-Guided Routing, termed TAME, that reformulates MSA as an uncertainty-guided refinement paradigm, where the language prior is calibrated and enhanced by selectively trusted nonverbal evidence. Specifically, TAME adopts an asymmetric Mixture-of-Modality-Experts framework, in which textual features act as a fixed and always-activated shared expert, while audio-textual and video-textual cross-modal branches serve as dynamically routed auxiliary experts. Furthermore, we introduce lightweight Prophet Heads to quantify the sample-level predictive uncertainty of each individual modality, and this uncertainty metric is further incorporated into the modality router to realize reliability-aware expert aggregation and fusion. Experiments on CMU-MOSI, CMU-MOSEI, and CH-SIMS datasets demonstrate that TAME achieves state-of-the-art performance on the majority of metrics while reducing parameter count by up to 78.7% and FLOPs by up to 41.2% over the mixture-of-expert baseline. %These results confirm that asymmetric expert construction with uncertainty-guided routing is an effective paradigm for MSA.
