---
title: "Behavioral Affinity Transduction for Zero-Shot Vision-Language Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03132"
tags: ["BAT", "零样本分类", "视觉语言模型"]
---

# Behavioral Affinity Transduction for Zero-Shot Vision-Language Classification

提出BAT用类别响应画像构建稀疏图做邻域传导，零样本VLM分类平均提升最多4.22点。

[阅读原文](https://arxiv.org/abs/2611.03132)

## 内容

arXiv:2611.03132v1 Announce Type: new
Abstract: An image that is hard to classify on its own may have a helpful neighbor in the same unlabeled batch. Zero-shot vision-language models (VLMs) score images independently and leave this evidence unused. We study small unlabeled query batches with no labeled examples. Visual similarity can reflect pose or background, so it may connect images from different classes. Each image's scores over the class vocabulary offer another way to choose neighbors. We introduce Behavioral Affinity Transduction (BAT), which builds a sparse graph from these class-response profiles. The graph supplies neighbor evidence during prediction. For EM-Dirichlet, it also screens candidate classes and initializes assignments. BAT plugs into direct and iterative readouts of a frozen VLM. Across diverse datasets, BAT improves the mean accuracy of every tested readout. In the main RN50 comparison, soft and hard EM-Dirichlet gain $4.22$ and $2.72$ percentage points.
