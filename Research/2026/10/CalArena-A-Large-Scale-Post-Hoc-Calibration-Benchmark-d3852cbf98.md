---
title: "CalArena: A Large-Scale Post-Hoc Calibration Benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30188"
tags: ["CalArena", "后验校准", "PHI指标"]
---

# CalArena: A Large-Scale Post-Hoc Calibration Benchmark

发布近2000个实验的后验校准基准CalArena并提出PHI指标，发现平滑校准函数优于分箱方法。

[阅读原文](https://arxiv.org/abs/2605.30188)

## 内容

arXiv:2605.30188v3 Announce Type: replace-cross
Abstract: Reliable probability estimates are critical in many machine learning applications, yet modern classifiers are often poorly calibrated. Post-hoc calibration provides a simple and widely used solution, but the large number of proposed methods, combined with small-scale and inconsistent evaluations, makes it difficult to determine which approaches are truly effective in practice. We introduce a large-scale, standardized benchmark for post-hoc calibration, covering nearly 2000 experiments across tabular and computer vision tasks, including binary, multiclass, and large-scale classification settings. Our benchmark aggregates predictions from a diverse set of classical models, modern deep learning architectures, and foundation models, and provides unified, reproducible implementations of dozens of calibration methods within a common evaluation framework. We argue that Post-Hoc Improvement (PHI) in proper scoring rules offers a principled alternative to traditional calibration error estimators for comparing post-hoc methods, capturing both calibration quality and potential degradation to the model's predictive performance. Using this framework, we conduct the most comprehensive empirical study of post-hoc calibration to date. Our results reveal consistent patterns across domains: smooth calibration functions outperform binning-based approaches, dedicated multiclass methods are essential in high-dimensional settings, and generic machine learning models are not competitive without calibration-specific design. To facilitate future research, we release all data, code, and evaluation tools, providing a plug-and-play benchmark for developing and comparing calibration methods.
