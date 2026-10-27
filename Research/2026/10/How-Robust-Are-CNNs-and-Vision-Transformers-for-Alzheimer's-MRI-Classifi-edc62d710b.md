---
title: "How Robust Are CNNs and Vision Transformers for Alzheimer's MRI Classification Across Datasets?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33416"
tags: ["阿尔茨海默MRI", "ViT-Large", "跨数据集"]
---

# How Robust Are CNNs and Vision Transformers for Alzheimer's MRI Classification Across Datasets?

在三个预处理标准化的MRI数据集上比较五种架构的阿尔茨海默分期分类，ViT-Large在三者均最佳，最高99.84%准确率与99.86%宏F1。

[阅读原文](https://arxiv.org/abs/2610.33416)

## 内容

arXiv:2610.33416v1 Announce Type: new
Abstract: Accurate assessment of Alzheimer's disease stages from MRI is important for understanding disease progression and supporting the development of computer-aided analysis tools. Deep learning models have shown promising results for Alzheimer's disease classification from MRI. However, when evaluated on single datasets, it is difficult to determine whether the observed performance reflects consistent architectural behavior or dataset-specific effects. In this work, we present a multi-dataset benchmarking framework with standardized preprocessing and evaluation. We compare five architectures: ResNet-50, ReXNet-150, Swin Transformer, ViT-Base, and ViT-Large. The models are evaluated across three MRI datasets representing severe class imbalance, train-test distribution mismatch, and large-scale augmentation. The results show broadly consistent performance patterns across datasets, with ViT-Large achieving the best performance on all three datasets and reaching up to 99.84% accuracy and 99.86% macro F1. Performance differences between architectures are most pronounced under distribution mismatch and considerably smaller in the augmented-data setting. Across datasets, lower class-level performance is observed primarily among adjacent early-stage categories, particularly Very Mild and Mild impairment. These findings highlight the importance of evaluating deep learning architectures across multiple data conditions rather than relying on single-dataset performance.
