---
title: "Reaction precedents extend retrosynthetic prediction beyond training coverage"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40249"
tags: ["逆合成", "反应先例", "检索增强"]
---

# Reaction precedents extend retrosynthetic prediction beyond training coverage

研究推理时反应先例检索能否扩展逆合成预测，无需参数更新即可提升训练未覆盖变换的准确率。

[阅读原文](https://arxiv.org/abs/2610.40249)

## 内容

arXiv:2610.40249v1 Announce Type: new
Abstract: Reaction precedents guide retrosynthesis, but how far they can compensate for gaps in task-specific training coverage remains unclear. Using 2.71 million reactions, we restricted training and retrieval coverage by transformation or time, then expanded only the retrieval corpus with model parameters fixed. For transformations excluded from training, mean Top-1 accuracy increased from 13.0% to 58.0% on a historical test set and from 4.9% to 23.1% on a temporally held-out test set. For temporal coverage gaps, retrieval expansion enabled a model trained on records before 2017 to match or exceed a non-retrieval model trained on records before 2025 on both test sets. Without task-specific fine-tuning, precedents improved all 14 representative general-purpose models on both test sets and USPTO-50K; the strongest with precedents surpassed all eight representative specialized models. These findings show that inference-time reaction precedents can extend retrosynthetic prediction beyond task-specific training coverage without parameter updates.
