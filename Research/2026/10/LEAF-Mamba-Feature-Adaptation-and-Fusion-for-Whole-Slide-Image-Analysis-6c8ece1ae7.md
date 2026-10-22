---
title: "LEAF-Mamba: Feature Adaptation and Fusion for Whole Slide Image Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29746"
tags: ["LEAF-Mamba", "全切片图像", "多示例学习"]
---

# LEAF-Mamba: Feature Adaptation and Fusion for Whole Slide Image Analysis

提出LEAF-Mamba，用重建正则适配器与Mamba+卷积并行流融合冻结特征，提升切片级诊断与生存预测。

[阅读原文](https://arxiv.org/abs/2610.29746)

## 内容

arXiv:2610.29746v1 Announce Type: new
Abstract: Whole slide image (WSI) analysis enables computational diagnosis and prognosis, but gigapixel images and limited annotations make slide-level learning challenging. Multiple instance learning addresses this task by aggregating patch representations from frozen pretrained encoders. Recently, Mamba has enabled efficient modeling of long patch sequences. However, task supervision alone does not explicitly constrain information recovery during feature adaptation, while Mamba couples local processing with long-range propagation rather than retaining separate representations for fusion. Motivated by these challenges, we introduce LEAF-Mamba, a framework that jointly addresses latent evidence adaptation and fusion for frozen-feature WSI analysis. A reconstruction-regularized adapter learns compact, task-specific representations while reconstructing the input features. Parallel Mamba and convolutional streams then capture long-range dependencies and sequence-local interactions, with an input-dependent gate modulating their joint representation before slide-level pooling. Experiments across feature extractors demonstrate improved average performance over strong MIL baselines in both diagnostic classification and survival prediction. Component analyses further support the contributions of adaptation and fusion. These findings highlight the value of jointly designing feature transformation and contextual aggregation to translate pretrained representations into effective slide-level predictions.
