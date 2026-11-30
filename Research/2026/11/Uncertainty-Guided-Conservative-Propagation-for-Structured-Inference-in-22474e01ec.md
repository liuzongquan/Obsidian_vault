---
title: "Uncertainty-Guided Conservative Propagation for Structured Inference in Vessel Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20543"
tags: ["UGCP", "血管分割", "不确定性传播"]
---

# Uncertainty-Guided Conservative Propagation for Structured Inference in Vessel Segmentation

提出不确定性引导保守传播模块UGCP，可插拔提升血管分割的clDice并降低Betti-0误差。

[阅读原文](https://arxiv.org/abs/2605.20543)

## 内容

arXiv:2605.20543v2 Announce Type: replace
Abstract: Accurate and structurally consistent vessel segmentation is essential for downstream tasks such as vascular morphology analysis, stenosis assessment, and hemodynamic modeling. However, most existing methods directly use the single-pass output of a backbone network as the final prediction and lack an explicit model-internal mechanism that leverages predictive uncertainty and local structural information to further correct weak responses, vessel discontinuities, and structural inconsistencies. To address this limitation, we propose Uncertainty-Guided Conservative Propagation (UGCP), which formulates the initial segmentation logits as a finite-step state-update process. UGCP uses relative uncertainty between neighboring locations to regulate propagation direction, employs structure-aware modulation to suppress incompatible interactions, and introduces a source term to limit update drift. UGCP is differentiable and can be integrated into different segmentation networks for end-to-end optimization. We evaluated UGCP with five-fold cross-validation on four public datasets covering both 2D and 3D vessel segmentation, using generic convolutional networks, Transformers, and vessel-specific architectures. The results show that UGCP generally preserves regional overlap performance while improving centerline Dice (clDice) by 0.0032 to 0.0253 and reducing Betti-0 error by approximately 10.9% to 60.1% across all evaluated configurations. Ablation and visualization analyses further support the contributions of the proposed update components. These findings suggest the potential of UGCP to provide a more reliable segmentation basis for downstream analyses that depend on complete vascular geometry. The code is available at https://github.com/chenzhao2023/UGCP\_PR.
