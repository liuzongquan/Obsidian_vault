---
title: "TALD: Transferability-Aware Logit Disentanglement for Cross-Modal Knowledge Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25126"
tags: ["TALD", "跨模态蒸馏", "负迁移"]
---

# TALD: Transferability-Aware Logit Disentanglement for Cross-Modal Knowledge Distillation

两阶段拆分教师logit为模态通用与特定成分并自适应融合，在五个基准上取得最高平均增益与正迁移频率。

[阅读原文](https://arxiv.org/abs/2611.25126)

## 内容

arXiv:2611.25126v1 Announce Type: new
Abstract: Cross-modal knowledge distillation can incur negative transfer when source-modality supervision conflicts with the target modality's discriminative characteristics. We propose TALD, a two-stage framework for Transferability-Aware Logit Disentanglement in class-aligned logit space. Guided by task-dependent self-benefiting and cross-modal exclusivity criteria, a Residual Disentangler decomposes logits from a teacher and an independently trained target-modality reference student into modality-general and modality-specific components. A Sample-Adaptive Modulator regulates decomposition constraints and sample-specific fusion weights. The learned modality-general components are then adaptively fused to supervise the final student. Across five benchmarks spanning vision, audio, and text, TALD achieves the largest mean accuracy gain and highest positive-transfer frequency among the compared methods. Across ten transfer directions with five runs each, TALD improves over training without distillation in 84% of evaluations, compared with at most 70% for the baselines, while offering a favorable accuracy-efficiency trade-off. We plan to release the code.
