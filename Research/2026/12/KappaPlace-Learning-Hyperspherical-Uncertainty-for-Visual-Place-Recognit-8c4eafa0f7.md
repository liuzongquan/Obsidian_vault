---
title: "KappaPlace: Learning Hyperspherical Uncertainty for Visual Place Recognition via Prototype-Anchored Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19435"
tags: ["KappaPlace", "不确定性估计", "视觉定位"]
---

# KappaPlace: Learning Hyperspherical Uncertainty for Visual Place Recognition via Prototype-Anchored Supervision

提出原型锚定的vMF不确定性建模方法KappaPlace，降低视觉地点识别的校准误差并保持召回率。

[阅读原文](https://arxiv.org/abs/2605.19435)

## 内容

arXiv:2605.19435v2 Announce Type: replace-cross
Abstract: Visual Place Recognition (VPR) is critical for autonomous navigation, yet state-of-the-art methods lack well-calibrated uncertainty estimates and cannot reliably signal when a query is visually ambiguous or a retrieved match is likely incorrect. We propose KappaPlace, a framework for estimating the uncertainty of query descriptors and retrieved matches in VPR. Our core contribution is a prototype-anchored supervision strategy that leverages geographic class representatives or batch-level positive centroids as targets for a probabilistic objective, naturally supporting both classification and contrastive VPR methods. We model image descriptors as von Mises-Fisher (vMF) variables and train a lightweight module to predict the concentration parameter as a proxy for uncertainty. We evaluate KappaPlace on classification-based VPR across convolutional and transformer backbones, while demonstrating its extension to contrastive paradigms. Across a diverse set of VPR benchmarks, KappaPlace reduces Expected Calibration Error compared to existing baselines while preserving the recall of frozen backbones. Beyond post-training uncertainty learning, we also explore joint end-to-end training with the VPR backbone, showing that KappaPlace can simultaneously reduce calibration error and improve recall. On challenging splits, query-level confidence effectively filters out likely failure cases. In addition, predicted concentration consistently tracks progressive visual corruptions, while match-level confidence correlates with dense geometric inliers. Overall, KappaPlace provides a reliable confidence signal for robust decision-making in VPR pipelines. Our code is available at https://github.com/mayayank95/KappaPlace.
