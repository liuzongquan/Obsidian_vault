---
title: "Parameter-Efficient Adaptation of Qwen3-VL for Handwritten Mathematical Expression Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27208"
tags: ["Qwen3-VL", "手写公式识别", "LoRA"]
---

# Parameter-Efficient Adaptation of Qwen3-VL for Handwritten Mathematical Expression Recognition

4比特Qwen3-VL-4B加秩16 LoRA识别手写数学公式，CROHME测试集精确匹配43.74%，远超ViT基线4.92%。

[阅读原文](https://arxiv.org/abs/2611.27208)

## 内容

arXiv:2611.27208v1 Announce Type: cross
Abstract: Handwritten mathematical expression recognition (HMER) requires joint recovery of symbol identity and two-dimensional syntax, so a locally plausible transcription may still be structurally wrong. We study whether a compact vision-language model can be adapted to generate linearized Symbol Label Graphs (SLGs) under limited computing resources. Starting from a 4-bit Qwen3-VL-4B checkpoint, we apply rank-16 Low-Rank Adaptation to the vision, language, attention, and MLP modules and train with instruction-formatted CROHME 2019 examples. We compare this model with an internally implemented ViT-Transformer baseline, a zero-shot Qwen3-VL configuration, and additional internally evaluated alternatives. On the 1,198 valid CROHME test examples, the CROHME-only model obtains 524 exact matches (43.74%) and a corpus BLEU-4 score of 77.67, compared with 4.92% and 43.26 for the task-specific ViT baseline. An ablation that adds 2,000 manually written, formula-guided samples decreases exact match to 42.32%, exposing a domain-alignment issue rather than an automatic benefit from more data. The principal contribution is therefore an evidence-backed, resource-efficient formulation of HMER as multimodal structural generation, together with a controlled data-composition ablation and an analysis of the remaining gap between local token overlap and globally correct structure.
