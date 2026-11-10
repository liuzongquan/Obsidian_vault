---
title: "CORP: Closed-Form One-shot Representation-Preserving Structured Pruning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.05243"
tags: ["CORP", "结构化剪枝", "DeiT"]
---

# CORP: Closed-Form One-shot Representation-Preserving Structured Pruning

CORP用闭式岭回归一次性剪除MLP与注意力结构，DeiT-Huge剪50%后仍保持83.24% Top-1。

[阅读原文](https://arxiv.org/abs/2602.05243)

## 内容

arXiv:2602.05243v3 Announce Type: replace-cross
Abstract: Transformers achieve strong accuracy but incur high compute and memory cost. Structured pruning reduces inference cost, but most methods rely on retraining or multi-stage optimization, which limits post-training deployment. We propose CORP, a closed-form one-shot structured pruning method that removes MLP dimensions and attention substructures using only unlabeled calibration data without gradients or fine-tuning. CORP formulates structured pruning as a representation recovery problem. It models removed components as affine functions of retained components and derives closed-form ridge regression solutions that fold compensation into model weights. This minimizes a layer-local affine/logit reconstruction objective under the calibration distribution. Experiments on ImageNet with DeiT reveal strong redundancy in both MLP and attention representations. With CORP, models retain high accuracy under aggressive sparsity. On DeiT-Huge, CORP achieves 83.24% Top-1 accuracy after pruning 50% of both MLP and attention structures.
