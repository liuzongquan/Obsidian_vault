---
title: "One Prior, Every Encoder: Distilling Where to Look into Histopathology MIL"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39859"
tags: ["Scout", "病理MIL", "注意力先验"]
---

# One Prior, Every Encoder: Distilling Where to Look into Histopathology MIL

提出Scout以监督而非权重初始化迁移注意力先验，跨15个编码器提升全切片病理MIL，无需额外推理成本。

[阅读原文](https://arxiv.org/abs/2611.39859)

## 内容

arXiv:2611.39859v1 Announce Type: new
Abstract: Multiple instance learning (MIL) aggregators for whole-slide image (WSI) analysis are typically trained from scratch for each task, often with few labels. Pretraining aggregators helps, but a pretrained aggregator serves only the patch encoder (PE) it was trained with, while the best PE differs across datasets. We ask whether a single prior can be reused across tasks and PEs. Using lesion annotations as an oracle, we show that evidence selection, rather than classification, is the main bottleneck in low-data MIL, identifying attention as the key knowledge to transfer. We identify two limitations of transferring this attention prior through aggregator weights: prior-adaptation entanglement, where freezing prevents task-specific adaptation while fine-tuning erodes useful attention, and feature-space entanglement, where pretrained weights remain tied to the feature space of a single PE. We propose Scout, a PE-agnostic attention prior that transfers attention as supervision rather than as weight initialization. A fixed bank of pathology anchors establishes a shared coordinate system across PEs, in which Scout learns consensus attention from multiple PE-specific teachers. Once frozen, Scout supervises task-specific aggregators through attention knowledge distillation (AKD), preserving the prior while allowing downstream adaptation. Without downstream task training, Scout ranks lesion patches more accurately (lesion AUROC) than aggregators trained from scratch on each task. Across eight benchmarks and 15 PEs, five unseen during pretraining, our method improves over scratch training by 3.1 points on seen PEs and 2.9 on unseen PEs, outperforming existing pretrained aggregators and slide foundation models in most comparisons. A single prior thus transfers across tasks and PEs without retraining or additional inference cost. Code is available at https://github.com/juhyeon-ai/OnePrior.
