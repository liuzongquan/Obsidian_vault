---
title: "Don't Pay Attention, PLANT It: Pretraining Attention via Learning-to-Rank"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.23066"
tags: ["PLANT", "多标签分类", "注意力初始化"]
---

# Don't Pay Attention, PLANT It: Pretraining Attention via Learning-to-Rank

PLANT用基于互信息增益的学习排序模型初始化标签注意力，适配多种LLM骨干，在ICD编码、法律主题分类上优于SOTA。

[阅读原文](https://arxiv.org/abs/2410.23066)

## 内容

arXiv:2410.23066v5 Announce Type: replace
Abstract: State-of-the-art Extreme Multi-Label Text Classification models rely on multi-label attention to focus on key tokens in input text, but learning good attention weights is challenging. We introduce PLANT (Pretrained and Leveraged AtteNTion), a plug-and-play strategy for initializing the label-attention module that operates on top of an LLM's output representations. PLANT works by planting label-specific attention using a Learning-to-Rank model trained on mutual information gain, before end-to-end fine-tuning. This architecture-agnostic approach integrates with LLM backbones (e.g., Mistral-7B, Llama-3.1-8B, DeepSeek-V3, and Phi-3-mini). PLANT outperforms SOTA methods across tasks like ICD coding, legal topic classification, and content recommendation, and improves fine-tuned LLMs in controlled comparisons outside the medical domain. Gains are largest on rare labels, although a training-free LLM extraction baseline remains competitive on rarely seen labels. Ablation studies confirm that attention initialization is a key driver of these gains. We make our code available at https://github.com/deb-official/plant
