---
title: "Retroactive Concept Bottleneck Models for Exemplar-Free Class-Incremental Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24445"
tags: ["RetroCBM", "概念瓶颈", "类增量学习"]
---

# Retroactive Concept Bottleneck Models for Exemplar-Free Class-Incremental Learning

提出RetroCBM保存视觉特征与VLM嵌入的少量统计量，通过回溯回归让新概念参与旧类预测，平均增量准确率相对提升18.1%。

[阅读原文](https://arxiv.org/abs/2611.24445)

## 内容

arXiv:2611.24445v1 Announce Type: new
Abstract: Exemplar-free class-incremental learning (EFCIL) requires models to learn new classes sequentially without retaining training samples from previous tasks. Continual concept bottleneck models (CBMs) make their predictions interpretable by identifying visual concepts in an image and using them to score each class. However, these methods typically focus on preserving learned concepts or approximating past classes with generated features, which can leave new concepts underused in old-class predictions. We propose RetroCBM, which retains a small set of vocabulary-independent statistics relating frozen visual features to the embedding space of a pretrained vision-language model. Even after earlier training images have been discarded, we can use these statistics to supervise new concepts. To do so, we develop a retroactive regression rule that yields the same predictor for each new concept as class-balanced ridge regression on all images seen so far. We then reproject the stored statistics to recover the full-history squared classification loss and thus learn how much each new concept should contribute to old-class predictions. Since the classifier may use systematic concept errors to distinguish nearby classes, we further introduce a graph-weighted penalty on the margin shifts caused by those errors. Across six datasets, RetroCBM outperforms state-of-the-art interpretable methods in all class-incremental settings, with an 18.1\% relative gain in mean average incremental accuracy over the strongest exemplar-free baseline.
