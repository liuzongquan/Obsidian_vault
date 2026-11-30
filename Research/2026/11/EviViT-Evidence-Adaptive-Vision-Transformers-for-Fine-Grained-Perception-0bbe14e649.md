---
title: "EviViT: Evidence-Adaptive Vision Transformers for Fine-Grained Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37123"
tags: ["EviViT", "细粒度感知", "视觉Token"]
---

# EviViT: Evidence-Adaptive Vision Transformers for Fine-Grained Perception

提出轻量附加模块EviViT，学习在何处读取细节并分配视觉Token，在九个模型上稳定提升细粒度精度。

[阅读原文](https://arxiv.org/abs/2609.37123)

## 内容

arXiv:2609.37123v2 Announce Type: replace
Abstract: Fine-grained visual perception enables vision-language models to distinguish subtle attributes and ground their answers in visual evidence. In high-resolution scenes, raising the resolution of the entire image spends visual tokens on irrelevant regions, while isolated crops can lose the context needed to interpret the selected evidence. We introduce EviViT, a lightweight attachment that learns where a pretrained vision transformer should acquire detail. Human visual-search traces supervise a question-conditioned evidence density, which guides regional re-reading from the original pixels and the allocation of visual tokens. A sparse, coordinate-aware bridge then connects the regional features to the global scene, allowing the model to interpret precise evidence in context. Learned with the model backbone frozen, the attachment serves both the base model and compatible post-trained descendants without refitting. Experiments across nine models show consistent gains in average fine-grained accuracy. On Qwen3-VL-4B and 8B, matched-budget comparisons show that EviViT outperforms global-only processing at every tested token ceiling while using fewer visual tokens on average.
