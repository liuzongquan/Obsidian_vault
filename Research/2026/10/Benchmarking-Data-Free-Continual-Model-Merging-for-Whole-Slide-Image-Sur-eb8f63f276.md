---
title: "Benchmarking Data-Free Continual Model Merging for Whole-Slide Image Survival Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32207"
tags: ["模型合并", "全切片图像", "生存分析"]
---

# Benchmarking Data-Free Continual Model Merging for Whole-Slide Image Survival Analysis

建立无数据持续模型合并端到端基准，在四个TCGA队列上比较六种合并策略与删失感知评估。

[阅读原文](https://arxiv.org/abs/2610.32207)

## 内容

arXiv:2610.32207v1 Announce Type: new
Abstract: Continual survival analysis on whole-slide images (WSIs) requires models to integrate knowledge from sequentially arriving cancer cohorts while preserving previously learned information. Model merging offers a data-free alternative by combining independently fine-tuned task experts without retaining previous training data. However, the relative behavior of different merging strategies for WSI-based survival prediction remains insufficiently understood. In this work, we establish an end-to-end benchmark for data-free continual model merging, covering task-specific fine-tuning, sequential merging, and inference under both TASK-IL and CLASS-IL settings. We systematically evaluate six representative merging strategies across four TCGA cancer cohorts and three task orders using C-index, IPCW C-index, Forgetting, and Backward Transfer under a controlled protocol. Results show that no merging strategy consistently dominates across all evaluation criteria, while censoring-aware evaluation can substantially alter the relative ranking of the compared methods. This benchmark provides a unified foundation for developing and evaluating more effective continual model merging methods for WSI-based survival analysis.
