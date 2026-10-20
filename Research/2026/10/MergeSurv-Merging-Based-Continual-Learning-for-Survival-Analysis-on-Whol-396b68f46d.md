---
title: "MergeSurv: Merging-Based Continual Learning for Survival Analysis on Whole-Slide Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04747"
tags: ["MergeSurv", "模型合并", "WSI生存分析"]
---

# MergeSurv: Merging-Based Continual Learning for Survival Analysis on Whole-Slide Images

提出MergeSurv，对病理视觉语言基础模型按任务独立微调后顺序合并参数，实现无需旧数据的持续学习，在四个TCGA队列优于常规持续学习方法。

[阅读原文](https://arxiv.org/abs/2607.04747)

## 内容

arXiv:2607.04747v2 Announce Type: replace
Abstract: Survival analysis on Whole Slide Images (WSIs) is important in computational pathology for prognosis estimation and treatment planning. However, existing survival models are typically trained independently for each cancer cohort, making continual adaptation computationally expensive for gigapixel-scale WSIs. In this study, we propose MergeSurv, a merging-based continual learning framework for WSI survival analysis. A pathology vision-language foundation model is independently fine-tuned on each task, and the learned parameters are sequentially merged into a unified model without storing previous training data. We further investigate two inference strategies: One-for-All (OFA) and Voting-Expert Aggregation (VEA). Experiments on four TCGA cohorts demonstrate that MergeSurv outperforms naive fine-tuning as well as representative regularization-based and rehearsal-based continual learning methods, while effectively reducing catastrophic forgetting. The results suggest that model merging is a promising direction for scalable and privacy-preserving continual learning in computational pathology.
