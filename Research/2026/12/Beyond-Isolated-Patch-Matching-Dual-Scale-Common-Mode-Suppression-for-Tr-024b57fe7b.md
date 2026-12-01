---
title: "Beyond Isolated Patch Matching: Dual-Scale Common-Mode Suppression for Training-Free Few-Shot Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38044"
tags: ["DINOv2", "少样本异常检测", "共模抑制"]
---

# Beyond Isolated Patch Matching: Dual-Scale Common-Mode Suppression for Training-Free Few-Shot Anomaly Detection

提出双尺度共模抑制方法，在冻结DINOv2单次前传中去除空间与分布共模，MVTec-AD 1-16样本I-AUROC达98.9%。

[阅读原文](https://arxiv.org/abs/2611.38044)

## 内容

arXiv:2611.38044v1 Announce Type: new
Abstract: Nearest-neighbor patch retrieval over frozen DINOv2 features offers a strong training-free baseline for few-shot anomaly detection. Yet isolated memory-bank cosine matching suffers from two forms of common-mode interference on the unit hypersphere. First, within each image, self-attention smoothing injects a shared neighborhood average, or spatial common mode, into intermediate tokens. When a defective component remains locally normal in appearance yet violates pose or layout, isolated retrieval still finds a normal match and misses the defect. Second, across the reference bank, strongly anisotropic normal variance, or distributional common mode, inflates baseline cosine similarity and compresses the angular margin for subtle defects, whereas full whitening amplifies tail noise under scarce exemplars. We unify both remedies as dual-scale common-mode suppression of the form I - alpha P followed by unit-sphere re-normalization in a single frozen DINOv2 forward pass. At the micro scale, hard spatial removal (alpha=1, P = c\_i c\_i^T) strips each mid-layer token's attended context to expose patch-to-context structural contrast, scored via reference-only calibration over only the top-5 appearance matches. At the macro scale, soft distributional attenuation (0 < alpha < 1, P = U U^T) dampens dominant reference variance offline while preserving mean orientation and coarse part alignment. Across MVTec-AD and VisA from 1-shot to 16-shot, our method consistently outperforms prior training-free baselines such as AnomalyDINO and SubspaceAD-B, achieving up to 98.9% I-AUROC on MVTec-AD and +3.6 pixel F1-max on VisA at under 8% runtime overhead.
