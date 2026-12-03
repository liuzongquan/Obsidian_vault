---
title: "Multimodal AI Detection In Two Words"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02621"
tags: ["AI生成检测", "MLLM", "REAL/AIGEN"]
---

# Multimodal AI Detection In Two Words

在多模态LLM词表加入REAL与AIGEN两个token只训嵌入，实现跨文本图像音视频的AI生成检测。

[阅读原文](https://arxiv.org/abs/2612.02621)

## 内容

arXiv:2612.02621v1 Announce Type: new
Abstract: AI-generated text, images, audio, and video are now ubiquitous and difficult for humans to reliably identify, making automated detection a practical necessity. Existing detectors are, however, largely unimodal and their predictions are not faithfully explainable. We propose a unified method that addresses both of these issues by extending neologism learning from steering of text generation to multimodal classification. We add two tokens $\lt\mathtt{REAL}\gt$ and $\lt\mathtt{AIGEN}\gt$, to the vocabulary of an otherwise-frozen multimodal LLM (MLLM) and train only their embedding rows (less than 0.001% of the backbone), making the model's next-token distribution encode the real vs. AI-generated prediction. Because all modalities exist in a shared input embedding space, the same token pair may apply across text, image, audio, and video without the need for modality-specific heads. We show that configurations trained on only some of these modalities do, in fact, transfer to held-out modalities. The trained tokens further admit natural-language descriptions of what $\lt\mathtt{REAL}\gt$ and $\lt\mathtt{AIGEN}\gt$ have come to mean, without explicit supervision; we validate their causal faithfulness via plug-in evaluation. Across text, audio, image, and video benchmarks, our method matches or exceeds modality-specific detectors and outperforms MLLM-based explainable detectors, despite training orders of magnitude fewer parameters without human-annotated explanations. Code, weights, and data are available at https://neologism-detection.github.io/.
