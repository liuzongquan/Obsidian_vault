---
title: "Scaling Laws for Multimodal Data Mixtures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.14423"
tags: ["多模态混合", "缩放律", "MoE"]
---

# Scaling Laws for Multimodal Data Mixtures

用268个MoE实验推导文本、视觉、音频数据混合缩放律，发现跨模态干扰高度不对称。

[阅读原文](https://arxiv.org/abs/2610.14423)

## 内容

arXiv:2610.14423v2 Announce Type: replace
Abstract: Frontier AI systems are increasingly natively multimodal, jointly pretrained on multiple modalities, such as text, vision, and audio. However, the scientific understanding of the multimodal data mixtures used to pretrain these systems --- how much of each modality to mix, and at what potential interference cost to the others --- is largely absent or gatekept. In this work, we derive data mixing scaling laws for three modalities: text, vision, and audio. Multimodal Large Language Models (MLLMs) increasingly adopt Mixture-of-Experts (MoE) architectures, as MoEs scale efficiently and partially limit cross-modal interference. We therefore use MoEs to conduct 268 experiments ranging from 457M to 8.3B parameters, on up to 150 billion tokens. Our work leads to multiple actionable insights into multimodal data mixing for training MLLMs. First, compute optima are modality-specific: audio modality is model-heavy, favoring scaling parameters over tokens, while text and vision require balanced scaling of model size and data. Second, repeating vision or audio data beyond 2x yields negligible benefits. Finally, cross-modal interactions are highly asymmetric: vision strongly interferes with audio, whereas audio's interference with learning text and vision is negligible. Overall, we provide a principled foundation for understanding the multimodal data mixtures needed to train frontier MLLMs.
