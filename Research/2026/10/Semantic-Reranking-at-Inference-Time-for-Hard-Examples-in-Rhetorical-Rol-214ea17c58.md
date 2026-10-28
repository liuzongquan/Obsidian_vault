---
title: "Semantic Reranking at Inference Time for Hard Examples in Rhetorical Role Labeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.18007"
tags: ["RISE", "修辞角色标注", "语义重排序"]
---

# Semantic Reranking at Inference Time for Hard Examples in Rhetorical Role Labeling

提出推理时语义重排序框架RISE，用对比学习的标签表示改进低置信样本，八个领域数据集macro-F1平均提升9.15点。

[阅读原文](https://arxiv.org/abs/2605.18007)

## 内容

arXiv:2605.18007v2 Announce Type: replace
Abstract: Rhetorical Role Labeling (RRL) assigns a functional role to each sentence in a document and is widely used in legal, medical, and scientific domains. While language models (LMs) achieve strong average performance, they remain unreliable on hard examples, where prediction confidence is low. Existing approaches typically handle uncertainty implicitly and treat labels as discrete identifiers, overlooking the semantic information encoded in label names. We introduce RISE, an inference-time semantic reranking framework that leverages label semantics to refine predictions on hard instances. RISE automatically identifies low-confidence predictions and reranks model outputs using contrastively learned label representations, without retraining or modifying the underlying model. Experiments on eight domain-specific RRL datasets with seven LMs, including encoder-based and causal architectures, show an average gain of +9.15 macro-F1 points on hard examples. For explainability, we further propose manual hardness annotations to study difficulty from both model and human perspectives, revealing a moderate agreement with Cohen's kappa = 0.40.
