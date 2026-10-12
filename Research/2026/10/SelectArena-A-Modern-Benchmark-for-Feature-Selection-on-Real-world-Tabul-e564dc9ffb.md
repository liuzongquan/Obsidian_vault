---
title: "SelectArena: A Modern Benchmark for Feature Selection on Real-world Tabular Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13644"
tags: ["SelectArena", "特征选择", "表格数据"]
---

# SelectArena: A Modern Benchmark for Feature Selection on Real-world Tabular Data

发布SelectArena基准，在71个真实表格数据集上比较15种特征选择方法并给出多维权衡。

[阅读原文](https://arxiv.org/abs/2610.13644)

## 内容

arXiv:2610.13644v1 Announce Type: cross
Abstract: Selecting a subset of features (columns) from a tabular dataset is a ubiquitous challenge in real-world applications. Industry experts seek to minimize model training costs, climate scientists require an interpretable subset of factors to understand extreme weather events, and clinicians need to choose among diagnostic tests due to financial and time constraints. When looking at the scientific literature to determine which feature selection method to use, practitioners across domains face an unrepresentative landscape of benchmarking. Despite extensive research, existing feature selection benchmarks provide limited guidance because they rely on outdated models, ad hoc evaluation protocols, or artificially generated data that do not reflect real-world problems. To close the gap between scientific benchmarking and real-world applications, we introduce SelectArena, a modern benchmark for feature selection. We compare 15 widely used feature selection methods on 71 manually curated real-world tabular datasets, covering classification and regression problems, using standardized evaluation protocols and state-of-the-art tabular (foundation) models. Our results reveal clear trade-offs across predictive performance, runtime, stability, and validity. Tree-based methods, CART and RFImportance, along with F-Test are Pareto-optimal when taking into account predictive performance and runtime. F-Test, information-theory-, and distance-based methods lead on stability and validity, with F-Test emerging as a balanced choice across our metrics. Search-based methods are slow, unstable and achieve low performance. SelectArena turns these findings into practical guidance and, as an extensible platform, supports future feature selection research.
