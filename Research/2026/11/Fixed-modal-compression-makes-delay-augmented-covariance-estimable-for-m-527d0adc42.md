---
title: "Fixed modal compression makes delay-augmented covariance estimable for motor-imagery EEG decoding: a cross-disciplinary benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34959"
tags: ["EEG", "协方差估计", "模态压缩"]
---

# Fixed modal compression makes delay-augmented covariance estimable for motor-imagery EEG decoding: a cross-disciplinary benchmark

用固定模态压缩使延迟增广协方差可估，在三个EEG数据集上优于宽带协方差。

[阅读原文](https://arxiv.org/abs/2611.34959)

## 内容

arXiv:2611.34959v1 Announce Type: cross
Abstract: Motor-imagery EEG decoders usually rely on spatial filters, band powers or covariance matrices. A delay-augmented covariance matrix (ACM) adds short-lag dynamics to that object but grows quadratically with channel count and becomes hard to estimate from few trials. We show that projecting the delayed state onto a small fixed set of scalp-mesh modes makes the augmented covariance usable in that regime. Ten closed-form representations adapted from meteorology, quantum information, seismology, cosmology and related fields were benchmarked against four controls on three public datasets (BNCI2014-001, Lee2019-MI, PhysionetMI; 169 participants; 22, 62 and 64 channels) under leakage-safe within-session cross-validation. A raw six-delay ACM reached 0.910, 0.827 and 0.657 ROC-AUC, falling below broadband covariance (0.678) on the 64-channel Physionet cohort, where it carries 73,920 coordinates for 36 training trials per fold. The same delayed covariance compressed to twelve fixed modes ranked first on every dataset (0.912, 0.847, 0.735 versus 0.868, 0.834, 0.678 for broadband covariance) and beat raw ACM by 0.020 on Lee and 0.077 on Physionet. A fixed geometric basis also outperformed a learned one: twelve mesh modes (0.911, 0.849, 0.739) exceeded sixteen data-adaptive EOFs (0.895, 0.805, 0.711), with the gap widening as trials per session fell. On Physionet the compressed delayed covariance and two other delay-embedded features cleared Holm correction over all thirty candidate-dataset tests. A per-step ablation attributes the gain to the delay embedding and its modal compression, not to trace normalization: the trace-normalized density tangent and its trace-free variant perform equally. The transferable ingredient is therefore a fixed modal compression that renders a delay-augmented covariance estimable when trials are scarce, rather than any disciplinary analogy.
