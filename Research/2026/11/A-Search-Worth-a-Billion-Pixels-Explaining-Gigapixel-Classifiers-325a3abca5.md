---
title: "A Search Worth a Billion Pixels: Explaining Gigapixel Classifiers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30578"
tags: ["WaFR", "千兆像素", "可解释性"]
---

# A Search Worth a Billion Pixels: Explaining Gigapixel Classifiers

提出WaFR小波查找精炼归因方法，面向千兆像素分类器，在8K图像定位实验保持高Pointing Game分数。

[阅读原文](https://arxiv.org/abs/2611.30578)

## 内容

arXiv:2611.30578v1 Announce Type: new
Abstract: Perturbation-based attribution methods explain model predictions without accessing their internal representations, but scaling them to high-resolution images requires balancing perturbation granularity and computational cost. Fine-grained perturbations require many model evaluations, whereas coarse masks may overlook small but relevant evidence. We introduce Wavelet Find-and-Refine (WaFR), a model-agnostic attribution method combining adaptive hierarchical search with sparse multiscale regression. By selectively refining regions that influence the prediction, WaFR maintains fine-grained localisation with a computational cost that depends on the spatial distribution of the evidence. As image resolution increases to 8,192 pixels per side, WaFR maintains a Pointing Game score of at least .995 in controlled localisation experiments, including at matched forward-pass budgets. On gigapixel whole-slide images, it requires a median of 176 forward passes and achieves the highest mean patch-level AUROC among the evaluated perturbation-based methods (.949).
