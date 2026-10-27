---
title: "VFM-Recon: Unlocking Cross-Domain Scene-Level Neural Reconstruction with Scale-Aligned Foundation Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.12657"
tags: ["VFM-Recon", "神经重建", "尺度对齐"]
---

# VFM-Recon: Unlocking Cross-Domain Scene-Level Neural Reconstruction with Scale-Aligned Foundation Priors

提出VFM-Recon对齐视觉基础模型尺度先验，在Tanks and Temples重建F1达73.5。

[阅读原文](https://arxiv.org/abs/2603.12657)

## 内容

arXiv:2603.12657v2 Announce Type: replace
Abstract: Scene-level neural volumetric reconstruction from monocular videos remains challenging, especially under severe domain shifts. Although recent advances in vision foundation models (VFMs) provide transferable generalized priors learned from large-scale data, their scale-ambiguous predictions are incompatible with the scale consistency required by volumetric fusion. To address this gap, we present VFM-Recon, the first attempt to bridge transferable VFM priors with scale-consistent requirements in scene-level neural reconstruction. Specifically, we first introduce a lightweight scale alignment stage that restores multi-view scale coherence. We then integrate pretrained VFM features into the neural volumetric reconstruction pipeline via lightweight task-specific adapters, which are trained for reconstruction while preserving the cross-domain robustness of pretrained representations. We train our model on ScanNet train split and evaluate on both in-distribution ScanNet test split and out-of-distribution TUM RGBD and Tanks and Temples datasets. The results demonstrate that our model achieves state-of-the-art performance across all dataset domains. In particular, on the challenging outdoor Tanks and Temples dataset, our model achieves an F1 score of 73.5 in reconstructed mesh evaluation, substantially outperforming the closest neural volumetric reconstruction competitor, SimpleRecon, with an F1 score of 35.7, as well as the closest VFM competitor, $\pi^3$, with an F1 score of 67.0.
