---
title: "ICON decomposition: Multivariate concept auditing reveals shortcuts that neural networks rely on"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.26083"
tags: ["ICON", "捷径学习", "概念审计"]
---

# ICON decomposition: Multivariate concept auditing reveals shortcuts that neural networks rely on

提出ICON把中间表示方差按概念与结果条件分解，比线性探针更准确地分离模型真正依赖的捷径概念。

[阅读原文](https://arxiv.org/abs/2608.26083)

## 内容

arXiv:2608.26083v4 Announce Type: replace-cross
Abstract: Deep neural networks often exploit spurious associations, a failure known as shortcut learning. Before deployment, models should therefore be audited for reliance on concepts such as acquisition artifacts and patient demographics. Current methods, including linear probes and concept activation vectors, measure concept reliance by asking whether each concept is decodable from a layer. We show that this framing is misleading: decodability reflects not only concept reliance but also correlations among concepts and the outcome in the auditing dataset. We reframe shortcut auditing as a decomposition of the variance of intermediary representations with Independent Canonical cONcepts (ICON). ICON quantifies the share of a layer's variance explained by each concept conditional on all other concepts and the outcome, and also reports the variance left unexplained. Because ICON explanations are comparable across layers, their trajectories distinguish concepts that drive predictions from those that are merely encoded in the representations. In simulated data with ground truth, ICON recovers concept importance more accurately than seven baselines. In skin-cancer and neuroimaging applications, it separates learned shortcuts from merely correlated concepts, which we confirm with independent validation checks.
