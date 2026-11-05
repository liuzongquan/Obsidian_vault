---
title: "A Dual-Path Architecture for Scaling Compute and Capacity in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30202"
tags: ["双路径架构", "计算容量解耦", "门控"]
---

# A Dual-Path Architecture for Scaling Compute and Capacity in LLMs

提出双路径Transformer块，将计算深度与参数容量解耦，同等FLOPs下少用17-33%参数。

[阅读原文](https://arxiv.org/abs/2605.30202)

## 内容

arXiv:2605.30202v2 Announce Type: replace
Abstract: Looped transformers apply a shared block multiple times and have emerged as a parameter-efficient route to scaling compute in language models. However, at fixed FLOPs a looped model has strictly less capacity than a baseline transformer. We argue that compute, the number of sequential operations applied to a hidden state, and capacity, the parameters available at a single step, are distinct scaling axes that standard transformer layers conflate. We propose a dual-path block that exposes both axes as parallel pathways within a single layer: a deep sublayer re-applied $K$ times with shared parameters, and a wide sublayer with an enlarged feed-forward network applied once, combined by independent per-token gates. At two FLOP budgets, the best dual-path configuration surpasses both iso-FLOP single-axis controls on aggregate language modelling, commonsense, and math metrics, while using 17-33% fewer parameters than the width-scaled baseline. The learned gates are directly interpretable and show systematic per-token allocation: function words and lexical content trend wide, while punctuation, symbols, and arithmetic tokens trend deep. Our results suggest that compute and capacity can be scaled separately, with the model balancing the two token by token.
