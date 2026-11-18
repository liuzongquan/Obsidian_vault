---
title: "Multi-Label Agreement: A Flexible Framework for Inter-Annotator Reliability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37292"
tags: ["标注一致性", "多标签", "Hamming一致度"]
---

# Multi-Label Agreement: A Flexible Framework for Inter-Annotator Reliability

提出多标签标注一致性框架MLA，用平均成对Hamming一致度同时计入共同选中与共同遗漏。

[阅读原文](https://arxiv.org/abs/2610.37292)

## 内容

arXiv:2610.37292v2 Announce Type: replace
Abstract: Reliable evaluation of inter-annotator agreement (IAA) is important for assessing the consistency of annotation processes. While established IAA metrics such as Cohen's kappa, Fleiss' kappa, and Krippendorff's alpha are commonly applied in single-label settings, multi-label tasks require additional decisions about how full label sets, joint selections, and joint omissions should be compared.
In this work, we present Multi-Label Agreement (MLA), a flexible framework for evaluating agreement in multi-label annotation tasks. MLA preserves the full binary label vectors assigned to each item and uses average pairwise Hamming agreement, thereby accounting for both joint selections and joint omissions. Its pooled-marginal form is not a mathematically independent coefficient: it is a chance-disagreement-weighted average of label-wise Fleiss/Scott-type coefficients and is closely related to Krippendorff's alpha with normalized Hamming distance. The framework supports pooled-marginal, Gwet AC1, and fixed-baseline normalizations, yields item-level, label-level, and corpus-level results, and includes a conditional minimum-agreement diagnostic. Through a worked example and Monte Carlo simulations, we show how the resulting values depend on label prevalence, the declared label inventory, and the selected model of expected agreement. We also provide a Python implementation. MLA thus offers a transparent and interpretable framework for multi-label agreement analysis without claiming that one normalization is universally preferable.
