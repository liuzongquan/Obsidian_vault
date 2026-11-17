---
title: "GRAFT: Cross-Backbone LoRA Reuse for Continual Language and Multimodal Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18638"
tags: ["GRAFT", "LoRA复用", "跨骨干迁移"]
---

# GRAFT: Cross-Backbone LoRA Reuse for Continual Language and Multimodal Learning

提出GRAFT，通过特征空间线性桥把已训练LoRA跨骨干迁移，实现Qwen2.5到多模态模型的适配器复用。

[阅读原文](https://arxiv.org/abs/2611.18638)

## 内容

arXiv:2611.18638v1 Announce Type: cross
Abstract: In continual learning, parameter-efficient fine-tuning enables large language models to acquire new capabilities through lightweight adapters such as LoRA, yet the reuse of pretrained adapters is typically restricted to models sharing the same backbone. This limits the transfer of learned capabilities from language models to multimodal models. We propose GRAFT (Generalist Reuse of Adapters via Feature-space Transfer), a framework for cross-backbone LoRA reuse. GRAFT retrieves the most relevant pretrained LoRA adapter from a modality-aware library and maps it into the target backbone through a learned linear bridge between corresponding source and target feature spaces. We evaluate GRAFT on ten Super-NaturalInstructions text tasks, transferring Qwen2.5 LoRAs to Qwen2.5-VL, and five multimodal tasks, where Qwen2.5-VL LoRAs are directly reused. Compared with randomly initialized LoRA adapters, GRAFT improves performance on most evaluated tasks. These results show that GRAFT provides a simple and effective mechanism for reusing learned capabilities across language and multimodal models in continual learning.
