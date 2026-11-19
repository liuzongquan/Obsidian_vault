---
title: "What Should Visual Place Recognition Be Invariant To? Rethinking Condition Invariance in Visual Place Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06847"
tags: ["DAR指标", "视觉位置识别", "条件不变性"]
---

# What Should Visual Place Recognition Be Invariant To? Rethinking Condition Invariance in Visual Place Recognition

提出Distractor-Augmented Recall度量视觉位置识别的条件盲性，并验证INLP后处理可提升现有方法表现。

[阅读原文](https://arxiv.org/abs/2608.06847)

## 内容

arXiv:2608.06847v2 Announce Type: replace-cross
Abstract: Condition invariance in Visual Place Recognition (VPR) is typically evaluated by matching queries from one condition against a database from another condition. This tests the ability to recognize the same place when the query's condition differs from the database's condition. However, to map large environments, a database can be built from images collected by multiple robots or across multiple traversals under different conditions. In this setting, condition blindness---the ability to remain invariant to condition differences among database images---becomes important, but standard cross-condition evaluation does not provide a controlled assessment of this ability. Therefore, we introduce Distractor-Augmented Recall (DAR) to measure condition blindness in a controlled manner. Across eleven methods and six datasets, we find that differences in condition blindness can be larger than Recall@1 alone would suggest. To improve the condition blindness that DAR reveals, we compare three methods that make VPR descriptors more invariant to condition changes through post-processing. Among the three methods, we demonstrate INLP on a database built from multiple traversals under different conditions, showing that it can improve the performance of existing VPR methods.
