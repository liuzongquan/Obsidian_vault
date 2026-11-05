---
title: "CounterFactual Retrieval for Evidence-Aware Individual Animal Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06864"
tags: ["反事实检索", "动物个体识别", "证据评估"]
---

# CounterFactual Retrieval for Evidence-Aware Individual Animal Identification

提出反事实前景检索协议，用约0.5M掩码评估动物个体识别是否依赖背景捷径。

[阅读原文](https://arxiv.org/abs/2611.06864)

## 内容

arXiv:2611.06864v1 Announce Type: cross
Abstract: Automated identification of individual animals is moving from small curated studies toward shared benchmarks and reusable foundation models. This progress is useful, but current evaluation leaves the evidence behind a match unresolved, i.e., high retrieval accuracy does not show whether a model used animal features or identity-correlated shortcuts. We address this with Counterfactual Foreground Retrieval (CFR), an evidence-aware evaluation protocol. CFR evaluates the same query-gallery task under different views: full image, foreground-only, and shortcut-only. The full-image measures standard retrieval performance; the foreground-only measures foreground-supported retrieval; and shortcut-only view measure how much identity signal is recoverable from background, or silhouette. This turns a retrieval score into an evidence profile: how well the model performs on the original images, how much of that performance remains when only the animal is visible, and how much identity signal remains recoverable when the animal is removed. We release around 0.5M masks for 34 datasets and code for mask generation and CFR evaluation.
