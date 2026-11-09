---
title: "Finite-sample Calibration Guarantees for Binary Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09120"
tags: ["校准保证", "二值分割", "有限样本"]
---

# Finite-sample Calibration Guarantees for Binary Segmentation

推导考虑空间依赖的有限样本校准误差上界，并给出满足该理论保证的事后校准方法。

[阅读原文](https://arxiv.org/abs/2611.09120)

## 内容

arXiv:2611.09120v1 Announce Type: new
Abstract: Machine learning based segmentation models are frequently miscalibrated, producing for each pixel a label prediction whose associated confidence does not accurately reflect the true underlying probability. This limitation is particularly critical in high-stakes applications such as medical image segmentation. Although several calibration methods have been proposed, only a small subset of them provides theoretical guarantees on the calibration error, i.e., they do not typically ensure that, with high probability, the model exhibits a low calibration error. In this work, we develop a post-hoc calibration method for which formal calibration guarantees can be established. To achieve this, we derive from standard concentration inequalities an improved theoretical bound that explicitly accounts for the spatial dependence inherent in binary segmentation outputs. We empirically demonstrate that the proposed calibrator satisfies the derived guarantee and outperforms existing post-hoc calibration approaches.
