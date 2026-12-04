---
title: "Rethinking Early Stopping: Refine, Then Calibrate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2501.19195"
tags: ["早期停止", "校准误差", "变分分解"]
---

# Rethinking Early Stopping: Refine, Then Calibrate

提出校准-细化误差的变分分解，主张先最小化细化误差再事后校准，稳定提升分类表现。

[阅读原文](https://arxiv.org/abs/2501.19195)

## 内容

arXiv:2501.19195v3 Announce Type: replace-cross
Abstract: Machine learning classifiers often produce probabilistic predictions that are critical for accurate and interpretable decision-making in various domains. The quality of these predictions is generally evaluated with proper losses, such as cross-entropy, which decompose into two components: calibration error assesses general under/overconfidence, while refinement error measures the ability to distinguish different classes. In this paper, we present a novel variational formulation of the calibration-refinement decomposition that sheds new light on post-hoc calibration, and enables rapid estimation of the different terms. Equipped with this new perspective, we provide theoretical and empirical evidence that calibration and refinement errors are not minimized simultaneously during training. Selecting the best epoch based on validation loss thus leads to a compromise point that is suboptimal for both terms. To address this, we propose minimizing refinement error only during training (Refine,...), before minimizing calibration error post hoc, using standard techniques (...then Calibrate). Our method integrates seamlessly with any classifier and consistently improves performance across diverse classification tasks.
