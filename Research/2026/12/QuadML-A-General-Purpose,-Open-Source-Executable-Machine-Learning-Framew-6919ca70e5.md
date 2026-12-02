---
title: "QuadML: A General-Purpose, Open-Source Executable Machine Learning Framework for Tabular Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01423"
tags: ["QuadML", "无代码", "表格数据"]
---

# QuadML: A General-Purpose, Open-Source Executable Machine Learning Framework for Tabular Data

发布开源无代码桌面工具QuadML，单次可搜索上万条流水线配置并支持分类回归生存与聚类四类任务。

[阅读原文](https://arxiv.org/abs/2612.01423)

## 内容

arXiv:2612.01423v1 Announce Type: cross
Abstract: Applying machine learning (ML) correctly requires many interdependent decisions, and subtle errors such as data leakage can silently inflate reported performance, placing rigorous ML beyond many domain researchers and burdening experienced practitioners. Code-based resources require programming, most graphical tools support few tasks and algorithms, and commercial cloud platforms are costly, opaque, and often incompatible with data-privacy constraints. Here we present QuadML, an open-source, no-code desktop application for classification, regression, survival (time-to-event) analysis, and clustering of tabular data in one guided graphical workflow, from automated quality screening and cleaning through preprocessing, training, and tuning to evaluation, interpretation, and reporting. A task-aware combinatorial search covers up to 36,000 pipeline configurations per run for classification, 28,800 for regression, 10,080 for survival analysis, and 4,590 for clustering, each tuned over its own parameters and hyperparameter space. In supervised tasks, every in-pipeline preprocessing step is fitted within cross-validation, and each configuration's best candidate is refit on the training partition and evaluated, without refitting, on held-out test and, optionally, external data. QuadML reports task-appropriate metrics and publication-ready figures, exposes the full results table rather than a single winner, leaves model choice to the analyst, and explains supervised models with different interpretability methods designed for each task. Every configuration is saved with its settings, hyperparameters, metrics, plot data, and, for supervised tasks, fitted pipeline. Of the 28 comparable tools, only four support survival analysis, and none offer all four tasks in one no-code workflow. We illustrate QuadML performance with 25 case studies per task (100 different datasets from different data sources).
