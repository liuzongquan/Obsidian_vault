---
title: "Beyond Invariance: Factor-wise Selective Treatment of Shifts for Multimodal Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21403"
tags: ["FaShift", "多模态", "分布偏移"]
---

# Beyond Invariance: Factor-wise Selective Treatment of Shifts for Multimodal Learning

提出按因子区分抑制、保留或衰减多模态分布偏移的FaShift框架，MOSI上OOD准确率与F1各提升1.5和3.6个点。

[阅读原文](https://arxiv.org/abs/2610.21403)

## 内容

arXiv:2610.21403v2 Announce Type: replace
Abstract: Distribution shifts pose a fundamental challenge to robust multimodal learning. Existing methods typically promote invariance by suppressing environment-dependent variations, implicitly applying a uniform treatment to shifted information. However, shifted information can have different predictive consequences: some contributes little to prediction, some remains reliably informative, and some exhibits environment-dependent predictive effects. This raises a fundamental question: which shifted information should be suppressed, preserved, or attenuated? To address this question, we propose FaShift, a factor-wise shift framework that diagnoses latent representation factors according to their distributional changes, intervention effects, and cross-environment stability. By factorizing multimodal representations and evaluating these complementary properties, FaShift distinguishes non-predictive factors, stably predictive factors, and predictively useful but unstable factors. It then selectively suppresses, preserves, or attenuates their contributions, rather than enforcing uniform invariance. Experiments on MOSI, MOSEI, and CH-SIMS show that FaShift achieves the best ID accuracy and F1 across all three datasets. Compared with the strongest competitors reporting OOD results, it improves OOD accuracy/F1 by 1.5/3.6 points on MOSI and 1.7/2.7 points on MOSEI, while achieving the best reported OOD accuracy and F1 on CH-SIMS.
