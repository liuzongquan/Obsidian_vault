---
title: "From Formulas to Protocols: A Compositional View of Binary Target Segmentation Metrics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00886"
tags: ["分割指标", "评价协议", "PySODMetrics"]
---

# From Formulas to Protocols: A Compositional View of Binary Target Segmentation Metrics

论文将二值目标分割指标拆为预测表示、目标提取等五阶段组合框架，分析协议选择对评测结果的影响。

[阅读原文](https://arxiv.org/abs/2607.00886)

## 内容

arXiv:2607.00886v2 Announce Type: replace
Abstract: Evaluation metrics are central to binary target segmentation because they determine how progress is measured, compared, and interpreted. In this paper, target denotes the task-defined positive region to be segmented rather than a generic foreground object. It may be salient, camouflaged, transparent, glass-like, mirror-like, shadow-like, lesion-like, or defined by other application-specific semantics. We treat metrics as compositions of modular design choices rather than isolated formulas. The proposed framework decomposes each metric into the five stages of prediction representation, target extraction, target matching, score computation, and metric reporting. Analyzing representative metrics by stage keeps their assumptions visible and shows how newer metrics address specific limits in earlier protocols. Controlled examples show how protocol choices affect evaluation outcomes and how existing mechanisms can be recombined for specific evaluation needs. We then discuss the resulting design space and its implications for task-aware evaluation protocols. Reference code is available at https://github.com/lartpang/PySODMetrics
