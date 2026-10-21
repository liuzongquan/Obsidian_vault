---
title: "Deep Auxiliary Learning via Bilevel Feature Optimization for Label-Efficient Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26954"
tags: ["辅助学习", "双层优化", "医学图像分割"]
---

# Deep Auxiliary Learning via Bilevel Feature Optimization for Label-Efficient Medical Image Segmentation

提出双层优化的辅助学习框架，用自动派生的辅助任务与特征通信模块提升少标签医学图像分割性能。

[阅读原文](https://arxiv.org/abs/2610.26954)

## 内容

arXiv:2610.26954v1 Announce Type: new
Abstract: Auxiliary learning (AL), which can improve the performance of a primary task by leveraging related auxiliary tasks, is commonly regarded as a special case of multi-task learning. Existing AL approaches typically require manually annotated auxiliary labels, increasing annotation costs, particularly in medical imaging where expert labeling is expensive. In this work, we investigate whether segmentation performance can be improved using auxiliary tasks whose labels are automatically derived from existing segmentation annotations, requiring no additional manual labeling. To address this, we propose a novel auxiliary learning framework, formulated as a bilevel optimization problem. Our method enables effective knowledge transfer between tasks via a feature communication module, enhancing the primary segmentation task. We evaluate the method on three medical image segmentation benchmarks under limited-label settings. The results demonstrate consistent improvements over state-of-the-art methods, achieving superior label efficiency. The code is publicly available at https://github.com/FupingWu90/ALBO.
