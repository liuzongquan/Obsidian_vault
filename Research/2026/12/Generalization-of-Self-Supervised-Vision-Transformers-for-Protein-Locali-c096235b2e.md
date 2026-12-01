---
title: "Generalization of Self-Supervised Vision Transformers for Protein Localization Across Microscopy Domains"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.05527"
tags: ["DINO", "蛋白质定位", "显微图像"]
---

# Generalization of Self-Supervised Vision Transformers for Protein Localization Across Microscopy Domains

研究DINO自监督ViT在跨显微域蛋白质定位中的迁移，HPA或ImageNet预训练模型宏F1最高达0.688。

[阅读原文](https://arxiv.org/abs/2602.05527)

## 内容

arXiv:2602.05527v3 Announce Type: replace
Abstract: Task-specific microscopy datasets are often small, making it difficult to train deep learning models that extract robust and meaningful features. While recent advances in self-supervised learning (SSL) have shown promise, particularly through pretraining on large, domain-specific datasets, the generalizability of these models across datasets with different staining protocols, imaging modalities, and channel configurations remains largely unexplored. Yet, this cross-domain transferability is essential, especially for small-scale studies that cannot afford to generate large annotated datasets. We therefore investigated whether DINO-pretrained Vision Transformers, trained on either natural images or domain-specific microscopy data, can generalize effectively to a downstream protein localization task on a distinct dataset. To this end, we generated embeddings using three DINO models pretrained on ImageNet-1k, HPA, and OpenCell data, respectively. We then assessed the quality of these embeddings by supervised training of a classification head to predict protein localization on the OpenCell dataset. Our results demonstrate the transferability of self-supervised DINO models pretrained on large datasets such as HPA and ImageNet-1k. Notably, the models pretrained on the microscopy-specific HPA dataset or on ImageNet-1k achieved the highest test performance, with a mean macro F1 score up to 0.688 (+/- 0.022). This even improves upon the task-specific DINO model trained directly on OpenCell data, which reached 0.631 (+/- 0.021). These results underscore the effectiveness of large-scale pretraining and suggest that even domain-unrelated models can generalize well to distinct microscopy datasets. Self-supervised methods like DINO, when pretrained on large datasets, can thus enable effective use of deep learning-derived features for fine-tuning on small, task-specific microscopy datasets.
