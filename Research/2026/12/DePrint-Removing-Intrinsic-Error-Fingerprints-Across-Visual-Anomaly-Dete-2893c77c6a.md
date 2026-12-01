---
title: "DePrint: Removing Intrinsic Error Fingerprints Across Visual Anomaly Detectors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38118"
tags: ["DePrint", "视觉异常检测", "免训练校准"]
---

# DePrint: Removing Intrinsic Error Fingerprints Across Visual Anomaly Detectors

发现异常检测器存在残差指纹，提出免训练即插即用校准器DePrint，14组检测器-数据集均提升。

[阅读原文](https://arxiv.org/abs/2611.38118)

## 内容

arXiv:2611.38118v1 Announce Type: new
Abstract: Visual anomaly detectors span memory-bank retrieval, mathematical modeling, and feature reconstruction, yet nearly all share one scoring bottleneck: they collapse a D-dimensional patch residual Delta = q - q\_hat into a pointwise scalar norm ||Delta||\_2. This implicitly treats normal residuals as isotropic, spatially independent noise. We show this assumption fails: every detector with a finite normal support set leaves a reproducible residual fingerprint governed by two incompatible geometries. In the channel domain, benign shifts concentrate inside a detector-specific low-rank subspace, while defects inject orthogonal energy. In the local spatial domain, 3x3 residual magnitudes form a non-convex order ideal determined by its Pareto-maximal frontier. Canceling both domains obeys a strict causal order: spatial calibration on raw scores degrades accuracy because unremoved channel drift inflates the upper normal boundary, whereas removing channel drift first tightens the frontier. We introduce DePrint, a training-free, model-agnostic calibrator combining a rank-32 uncentered SVD basis (Stage 1) with 32 greedy spatial Pareto prototypes (Stage 2) in 48.6 KB per class and 2.69 ms per image. Controlled 2x2 diagnostics on VisA confirm strong channel anisotropy (r\_eff/D = 0.159-0.417 vs. 0.957 null), diagonal dominance in causal transfer (up to +14.35 pp on PaDiM), and collapse of convex 9-D Mahalanobis modeling. Across 27-class, 3-seed benchmarks spanning seven few-shot detectors, DePrint-S1 improves the 6-metric mean on all 14 detector-dataset pairs (up to +7.44 I-AUC on PaDiM and +0.69 Avg. on official 2/4-shot INP-Former with zero retraining). On saturated full-shot checkpoints (Dinomaly and INP-Former), DePrint remains near-neutral while lifting VisA pixel localization via Stage 1 and raising INP-Former VisA I-AUC to 99.11% via Stage 2.
