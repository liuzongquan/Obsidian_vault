---
title: "Radial-Angular Geometry for Reliable Update Diagnosis in Noisy-Label Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.17429"
tags: ["噪声标签", "RGC", "更新诊断"]
---

# Radial-Angular Geometry for Reliable Update Diagnosis in Noisy-Label Learning

提出相对几何冲突RGC，将样本可靠性判定转为对观测标签更新方向的诊断，用EMA教师参考梯度区分难样本与误标样本，提升高噪声下准确率。

[阅读原文](https://arxiv.org/abs/2605.17429)

## 内容

arXiv:2605.17429v2 Announce Type: replace-cross
Abstract: Noisy-label methods often estimate sample reliability from forward-space signals such as loss, confidence, or entropy. These signals indicate whether a sample is difficult to predict, but they do not directly test whether its observed label induces a reliable parameter update. This gap matters because hard clean samples and mislabeled samples can have similar loss while inducing different updates. We recast reliability estimation as diagnosis of the observed-label update. The sample-wise empirical Fisher trace gives a backward-space measure of update energy: for the classifier layer, it factorizes into a prediction-residual term and a feature-sensitivity term, so it captures information beyond scalar loss. Trace, however, is still a radial magnitude signal and cannot decide whether a large update is useful or harmful. We therefore propose Relative Geometric Conflict (RGC), which compares the observed-label gradient with a reference gradient induced by an EMA teacher. The conflict term helps distinguish large but aligned hard-clean updates from large conflicting updates caused by corrupted labels. Across synthetic and real-world noisy-label benchmarks, RGC improves hard-clean preservation and accuracy under our evaluation protocol.
