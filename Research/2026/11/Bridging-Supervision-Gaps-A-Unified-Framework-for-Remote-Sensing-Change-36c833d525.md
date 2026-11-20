---
title: "Bridging Supervision Gaps: A Unified Framework for Remote Sensing Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.17747"
tags: ["变化检测", "混合监督", "遥感"]
---

# Bridging Supervision Gaps: A Unified Framework for Remote Sensing Change Detection

提出统一变化检测框架UniCD，在同一网络内支持全监督、弱监督、无监督与混合监督。

[阅读原文](https://arxiv.org/abs/2601.17747)

## 内容

arXiv:2601.17747v3 Announce Type: replace
Abstract: Change detection (CD) identifies surface changes from bi-temporal remote sensing imagery. Depending on annotation budgets and application contexts, real-world change labels take heterogeneous forms: pixel-level masks, image-level labels, unlabeled samples, or mixtures of these supervision types. However, most existing CD methods target a single supervision paradigm and cannot leverage complex annotation scenarios. To tackle this challenge, we present UniCD, a unified change detection framework that accommodates supervised, weakly supervised, unsupervised, and mixed-supervision learning within a single network. To bridge supervision granularity gaps, we design Supervision-Anchored Cross-Granularity Prototype Propagation, which constructs class-specific prototypes from pixel-level annotations and transfers reliable change semantics to image-level labeled and unlabeled samples. We further design Multi-source Consistency Rectification to filter unreliable pseudo labels and selectively recover informative pixels through multi-source evidence and cross-view consistency. Experiments on LEVIR-CD, WHU-CD, and CLCD demonstrate that UniCD consistently outperforms conventional mixed training, improving the average IoU by 3.02 percentage points across different mixed-supervision settings, while achieving state-of-the-art performance under individual supervision settings.
