---
title: "HistoLoop: Coarse-to-Fine Spatial Context Integration with a Looped Transformer for Histology-Based Spatial Gene Expression Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.28339"
tags: ["HistoLoop", "空间基因表达", "循环Transformer"]
---

# HistoLoop: Coarse-to-Fine Spatial Context Integration with a Looped Transformer for Histology-Based Spatial Gene Expression Prediction

提出由粗到细的循环Transformer，逐步在更细分辨率上吸收粗尺度上下文，提升H&E切片空间基因表达预测。

[阅读原文](https://arxiv.org/abs/2610.28339)

## 内容

arXiv:2610.28339v2 Announce Type: replace
Abstract: Inferring spatial gene expression from routine H&E slides requires interpreting local morphology within a tissue organization that spans multiple spatial scales. Existing multi-scale methods, however, compute regional summaries at each scale only once and then combine them across scales, rather than forming finer-scale summaries from representations that have already absorbed coarser-scale context. We propose HistoLoop, a looped Transformer that integrates spatial context progressively from coarse to fine. HistoLoop applies a shared set of modules across recurrent steps at increasingly fine resolutions, and constructs the context at each step from spot states that have already absorbed coarser-scale context. On HEST-1k, a single model trained jointly on six cancer types achieves a macro-averaged HVG50 Pearson correlation of 0.480, compared with 0.435 for the strongest baseline. Ablations show that the multi-resolution loop, the coarse-to-fine schedule, and the dependence of each step on updated spot states each contribute to this performance, and clustering analysis indicates that HistoLoop better preserves the multigene structure of tissue domains. On cancer types held out from training, HistoLoop attains the highest average correlation, although transfer to unseen cancer types remains challenging for all methods.
