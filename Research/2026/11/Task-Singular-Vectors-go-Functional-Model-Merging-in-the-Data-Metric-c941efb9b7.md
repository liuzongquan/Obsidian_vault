---
title: "Task Singular Vectors go Functional: Model Merging in the Data Metric"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35082"
tags: ["F-TSV", "模型合并", "数据度量"]
---

# Task Singular Vectors go Functional: Model Merging in the Data Metric

提出F-TSV，用数据诱导度量选择任务子空间与正交化，提升模型合并效果。

[阅读原文](https://arxiv.org/abs/2611.35082)

## 内容

arXiv:2611.35082v1 Announce Type: cross
Abstract: Spectral model merging compresses task vectors and reduces interference by orthogonalizing their retained directions. Existing methods make both decisions in the Euclidean geometry of weight space, however, directions that are orthogonal in parameter space can still overlap in the activations the model actually sees. We derive a joint least-squares perspective that unifies several existing merging methods in a common objective, and use it to replace Euclidean geometry with a data-induced metric estimated from a few unlabeled samples. Functional TSV (F-TSV) utilizes this metric to choose each task's low-rank subspace and to define cross-task orthogonality, while preserving the expert update within the chosen subspace. Our derivation predicts a square-root metric weighting, and validation sweeps across vision, GLUE, and generative merging select the same setting. Ablations reveal the main empirical effect: data-aware cross-task orthogonalization accounts for almost all of the gains in vision, whereas data-aware subspace selection contributes minimally outside GLUE. F-TSV is training-free, relies only on label-free metric, and produces a single checkpoint with no inference-time overhead, and it consistently improves over its Euclidean counterpart across all reported benchmarks.
