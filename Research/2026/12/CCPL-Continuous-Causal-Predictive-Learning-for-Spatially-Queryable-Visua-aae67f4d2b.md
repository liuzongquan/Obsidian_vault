---
title: "CCPL: Continuous Causal Predictive Learning for Spatially Queryable Visual Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03985"
tags: ["CCPL", "自监督", "空间查询表征"]
---

# CCPL: Continuous Causal Predictive Learning for Spatially Queryable Visual Representations

提出连续因果预测学习CCPL，用循环观察者与流匹配预测器学习可空间查询的视觉表征。

[阅读原文](https://arxiv.org/abs/2612.03985)

## 内容

arXiv:2612.03985v1 Announce Type: new
Abstract: We introduce Continuous Causal Predictive Learning (CCPL), a self-supervised objective for learning spatially queryable representations from sequential local observations. A recurrent observer integrates local glimpses, while a flow-matching predictor models the next glimpse latent conditioned on the observer's history feature and a continuous relative pan-and-zoom move. After pretraining, the same history feature can answer different relative-move queries without updating the observer. On ImageNet, spatial-query error decreases with observation history and increases when the memory is reset or the query-move conditioning is shuffled. The frozen model also runs beyond its training image size and history length, although linear-probe accuracy on its final feature declines. The frozen predictor supplies a category-label-free reward for a separate explorer, which reduces spatial-query error on all three base scans we evaluate. Spatial prediction and recognition favor different scans: several lattice scans recognize better despite higher spatial-query error, and the explorer's single-walk final-feature advantage reverses under multi-walk feature averaging. Spatial prediction quality and the recognition value of acquired observations therefore have to be evaluated separately.
