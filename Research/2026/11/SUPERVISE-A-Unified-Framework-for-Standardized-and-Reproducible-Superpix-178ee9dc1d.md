---
title: "SUPERVISE: A Unified Framework for Standardized and Reproducible Superpixel Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27753"
tags: ["SUPERVISE", "超像素评测", "评测基准"]
---

# SUPERVISE: A Unified Framework for Standardized and Reproducible Superpixel Evaluation

发布SUPERVISE超像素评测框架，在7个数据集31种方法上分析20项指标，发现指标高度相关冗余，建议精简指标集。

[阅读原文](https://arxiv.org/abs/2611.27753)

## 内容

arXiv:2611.27753v1 Announce Type: new
Abstract: Image segmentation into superpixels is a widely used technique in computer vision, with a large body of work developed over the years. Yet, its evaluation remains poorly standardized, as methods are compared under heterogeneous protocols, across inconsistent scale ranges, and with redundant or misaligned metric subsets. In this work, we introduce SUPERVISE (SUperpixel PERformance VISualization and Evaluation), a unified and reproducible benchmark that addresses these longstanding inconsistencies. Built on a scale-normalized protocol based on interpolation over the actual number of generated superpixels, SUPERVISE enables fair and consistent cross-method comparisons. We leverage this standardized framework to conduct the first large-scale statistical analysis of 20 evaluation metrics across 7 datasets and 31 methods, revealing strong inter-metric correlations and significant redundancy that challenge common evaluation practices. These findings provide empirical support for reporting a compact set of representative metrics. SUPERVISE is released as a lightweight, modular framework built on precomputed shared label maps, making large-scale reproducible evaluation accessible to the community. All code, label maps, and evaluation results are publicly available at: https://github.com/waldo-j/supervise
