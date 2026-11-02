---
title: "Implicit Assumptions About Tasks in Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41792"
tags: ["持续学习", "任务划分", "教师-学生"]
---

# Implicit Assumptions About Tasks in Continual Learning

持续学习研究区分数据、任务划分与学习器层面，实验显示划分粒度、顺序和相似度会改变测量结果。

[阅读原文](https://arxiv.org/abs/2610.41792)

## 内容

arXiv:2610.41792v1 Announce Type: cross
Abstract: Continual learning is the study of how a model accumulates knowledge from data received over time, rather than all at once. In practice, this is typically achieved by dividing a dataset into tasks and presenting them sequentially. Explanations of the resulting measurements take into account factors such as the similarity between segments, the rate at which the data changes and the order of presentation. Each of these factors can be defined in terms of the underlying data, the partition imposed on it, or the learner that encounters it. These levels do not necessarily coincide, and it is usually left implicit which level a reported quantity refers to. We separate these and identify which properties acquire a value at each level. In controlled teacher--student experiments, we demonstrate that partitioning the same underlying trajectory at different levels of granularity, changing the order of presentation, and varying the similarity structure of the underlying data all result in different measured outcomes. We review representative benchmarks to determine which of these properties are stated. Where the underlying data cannot be inspected, as in foundation models built on undisclosed pre-training corpora, its properties are inherited by the model's initial state, and the training applied on top of it can be described.
