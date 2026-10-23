---
title: "aggmetrics: Aggregating Classification Performance Measures for Machine Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30456"
tags: ["aggmetrics", "评估指标", "Python包"]
---

# aggmetrics: Aggregating Classification Performance Measures for Machine Learning

发布aggmetrics工具包，用四种聚合算子把二分类指标扩展到多分类、多标签、代价敏感与交叉验证等设置。

[阅读原文](https://arxiv.org/abs/2610.30456)

## 内容

arXiv:2610.30456v1 Announce Type: cross
Abstract: aggmetrics is a Python package that extends any binary performance measure expressed in the four confusion-matrix counts to multiclass, multilabel, ordinal, cost-sensitive, soft-label and cross-validation settings, by substituting one of four aggregation operators for what libraries usually expose as an average switch. The package also stores, for every measure, the structural properties that decide which identities apply to it, can infer those properties from a user-supplied formula, and uses them to warn when a measure is used where it does not behave as commonly assumed. Its test suite encodes the results of the companion theory as executable tests. The package is BSD-3 licensed, depends only on NumPy, and is available at https://github.com/rcprati/aggmetrics; documentation at https://aggmetrics.readthedocs.io.
