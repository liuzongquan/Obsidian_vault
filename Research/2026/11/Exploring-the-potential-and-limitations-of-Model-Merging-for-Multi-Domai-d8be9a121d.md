---
title: "Exploring the potential and limitations of Model Merging for Multi-Domain Adaptation in ASR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05354"
tags: ["模型合并", "多域ASR", "BoostedTSV-M"]
---

# Exploring the potential and limitations of Model Merging for Multi-Domain Adaptation in ASR

在10个欧洲葡萄牙语域上评测11种模型合并算法并提出BoostedTSV-M，单模型超越全量微调并保持分布外泛化。

[阅读原文](https://arxiv.org/abs/2603.05354)

## 内容

arXiv:2603.05354v2 Announce Type: replace
Abstract: Model merging is a scalable alternative to multi-task training that combines the capabilities of multiple specialised models into a single model. This is particularly attractive for large speech foundation models, which are typically adapted through domain-specific fine-tuning, resulting in multiple customised checkpoints, for which repeating full fine-tuning when new data becomes available is computationally prohibitive. In this work, we study model merging for multi-domain ASR and benchmark 11 merging algorithms for 10 European Portuguese domains, evaluating in-domain accuracy, robustness under distribution shift, as well as English and multilingual performance. We further propose BoostedTSV-M, a new merging algorithm based on TSV-M that mitigates rank collapse via singular-value boosting and improves numerical stability. Overall, our approach outperforms full fine-tuning on European Portuguese while preserving out-of-distribution generalisation in a single model.
