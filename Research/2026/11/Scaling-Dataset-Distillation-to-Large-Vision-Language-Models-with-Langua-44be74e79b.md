---
title: "Scaling Dataset Distillation to Large Vision-Language Models with Language-Label Mixing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35415"
tags: ["LLM-DD", "数据集蒸馏", "VLM"]
---

# Scaling Dataset Distillation to Large Vision-Language Models with Language-Label Mixing

提出LLM-DD，用语言标签混合蒸馏视觉语言模型数据集，ImageNet-100差距2.41点。

[阅读原文](https://arxiv.org/abs/2611.35415)

## 内容

arXiv:2611.35415v1 Announce Type: cross
Abstract: Dataset distillation for pre-trained models seeks a small synthetic set on which a lightweight head fitted on a frozen backbone matches a head fitted on the full training set. Existing methods use one-hot labels, which ignore how classes relate, and remain well below full-data accuracy at one image per class. We distill through large vision-language models (VLMs) such as Qwen3-VL and DeepSeek-VL2, whose language models supply class semantics but which provide neither a global image embedding nor a text embedding aligned with visual features. Our method, Language-Label Mixing Dataset Distillation (LLM-DD), pools the visual tokens at the input of the language model without executing the decoder, and supervises a closed-form ridge adapter with targets that mix language-derived class anchors with orthogonal label codes. We show that language guidance adds no cost to the closed-form solve, which depends on the language model only through a class-level kernel. On ImageNet-100 with one image per class, LLM-DD is within 2.41 points of full-data training, compared with 5.6 points for the strongest prior method. Compared with gradient matching on the encoder parameters of the same VLMs, it is more accurate, up to 21.5x faster, and transfers better to unseen encoders.
