---
title: "ReVar3R: Gauge-Aware Perturbation Uncertainty for Feed-Forward 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07883"
tags: ["ReVar3R", "不确定性估计", "3D重建"]
---

# ReVar3R: Gauge-Aware Perturbation Uncertainty for Feed-Forward 3D Reconstruction

提出ReVar3R，在计算逐点方差前对齐相似变换，降低前馈3D重建的规范不确定性。

[阅读原文](https://arxiv.org/abs/2610.07883)

## 内容

arXiv:2610.07883v2 Announce Type: replace
Abstract: A correctly reconstructed distant point appears uncertain even when a frozen 3D model processes equivalent inputs because its output frame rotates fractionally. This exposes a weakness of trainingfree perturbation uncertainty: when outputs contain an unobserved symmetry, run-to-run variation potentially reflects symmetry rather than error. Existing alternatives have trade-offs: built-in confidence is outperformed in most evaluated conditions, while trained evidential heads require modelspecific supervision. For point maps, this research derives a closed-form, error-independent variance term that grows with scene extent and potentially overwhelms the desired signal. Simulation reproduces the effect; all 30 real VGGT view-sets tested exhibit its predicted $\|x\_p\|^2$ signature. ReVar3R robustly registers predictions to a common similarity frame before computing per-point variance, without retraining or modifying the frozen model. Optional calibration and fusion use a held-out split. Across VGGT, {\pi}3, and MASt3R on six datasets, the same estimator on every backbone lowers AUSE below built-in confidence in 15 of 18 conditions. The staged evaluation yields 11 of 18 wins for the label-free core, 12/18 for label-free equal-weight fusion, 14/18 with held-out weights, and 15/18 when the built-in signal is included. Against a trained evidential head, the result is a trade-off: the head calibrates magnitude better and leads in its training domain, whereas ReVar3R transfers across backbones without adaptation. Its ranking improves point filtering, but it does not detect stable systematic bias, aid novel-view synthesis, or transfer calibration across domains.
