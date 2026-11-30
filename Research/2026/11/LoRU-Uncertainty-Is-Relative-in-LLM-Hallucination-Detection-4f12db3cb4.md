---
title: "LoRU: Uncertainty Is Relative in LLM Hallucination Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36630"
tags: ["LoRU", "幻觉检测", "不确定性"]
---

# LoRU: Uncertainty Is Relative in LLM Hallucination Detection

提出免训练LoRU框架，用局部相对不确定性聚合改进LLM幻觉检测，平均AUROC提升5.5%。

[阅读原文](https://arxiv.org/abs/2611.36630)

## 内容

arXiv:2611.36630v1 Announce Type: cross
Abstract: Uncertainty-based hallucination detection uses uncertainty signals to assess the risk of hallucinations in generated responses. In long, multi-step reasoning, these signals are distributed across tokens and reasoning steps, raising a key question: how should uncertainty evidence from different parts of a generation be combined to distinguish correct from incorrect final answers? We systematically examine two properties relevant to this aggregation problem. We find that preceding context can substantially shift the uncertainty assigned to the same downstream answer, while uncertainty dependence quickly weakens with increasing distance between tokens. Motivated by the findings, we introduce Local Relative Uncertainty (LoRU), a training-free plug-in framework that uses local uncertainty comparisons to guide evidence aggregation. To account for context-dependent uncertainty shifts, LoRU uses relative ranks rather than absolute magnitudes alone. Guided by the observed decay of uncertainty dependence with distance, it computes these ranks within sliding windows of recent tokens. Across 65 experimental settings spanning different models, datasets, and uncertainty estimation methods, LoRU's aggregation strategies achieve AUROC improvements in 76.9% of cases, with an average relative gain of 5.5%.
