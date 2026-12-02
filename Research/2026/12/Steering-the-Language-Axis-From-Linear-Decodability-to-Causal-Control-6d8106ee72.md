---
title: "Steering the Language Axis: From Linear Decodability to Causal Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.12334"
tags: ["语言轴", "因果干预", "多语言控制"]
---

# Steering the Language Axis: From Linear Decodability to Causal Control

跨7个模型约132万条序列做因果干预，发现语言身份可被紧凑激活方向因果控制，且有效干预层随模型与语对变化。

[阅读原文](https://arxiv.org/abs/2608.12334)

## 内容

arXiv:2608.12334v2 Announce Type: replace-cross
Abstract: Despite the impressive multilingual capabilities of Large Language Models, the latent dynamics dictating language selection remain poorly understood. We ask whether language identity is merely linearly decodable from hidden states or can be causally controlled by a compact activation direction. We conduct a large-scale causal intervention analysis across seven model instances spanning 1B-27B parameters and four model families, comprising approximately 1.32 million generated sequences. We isolate PCA-derived "language axes" to perform steering and ablation experiments across English-Chinese, English-Spanish, and Chinese-Spanish settings.
Steering along these directions reliably alters output language across models and language pairs, demonstrating that linearly decodable language structure can be causally effective during generation. However, this control is not governed by a single universal layer or fixed steering pattern. Instead, effective intervention regions vary with model family, language pair, steering direction, and scale.
Steering toward English is more stable than steering away from it across English-centered settings, but this asymmetry does not generalize to Chinese-Spanish. Aggressive late-layer interventions cause model degeneration, though its onset and nature depend on the model and direction.
Through BERTScore, LLM-as-a-judge evaluation, and ARC-Easy task-based evaluation, we show that language control can preserve meaning and performance, while aggressive or poorly placed steering can trigger semantic drift and task failures. These findings demonstrate that language identity is not only linearly decodable, but causally effective as a structured, direction-dependent, and layer-specific feature of multilingual model representations.
