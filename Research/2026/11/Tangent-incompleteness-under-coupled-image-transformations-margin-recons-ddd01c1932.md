---
title: "Tangent incompleteness under coupled image transformations: margin reconstruction and decision consequences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28110"
tags: ["图像变换", "边缘重建", "鲁棒性"]
---

# Tangent incompleteness under coupled image transformations: margin reconstruction and decision consequences

分析耦合几何变换下分类器边缘的一阶不可加性，改进翻转预测与威胁选择。

[阅读原文](https://arxiv.org/abs/2611.28110)

## 内容

arXiv:2611.28110v1 Announce Type: new
Abstract: Can accurate responses to individual geometric image transformations recover their combined effect on a classifier's decision? For identity-aligned bilinear resampling, coordinatewise assembly may fail at first order. Projecting the implemented transformation onto a fixed logit-margin gradient, we derive a linear term plus signed absolute-value ridges. An exact even--odd identity and ridge-cancellation conditions characterize the missing information. Under independent parameter laws, a noncancelling off-coordinate ridge obstructs even unrestricted additive fits. The coupled correction has $O(s^2)$ projected error, versus a possible $\Theta(s)$ axiswise defect; transfer to realized network margins requires local smoothness. Projected RMS errors fall by 82.96% on CIFAR-10 and 82.38% on ImageNetV2 relative to axiswise assembly; realized fixed-pair margin RMS errors fall by 39.75% and 42.73%. The representation prospectively identifies nine strict nonadditive network-margin sign configurations and permits exact minimization of a three-parameter threat surrogate, with conditional selection-regret guarantees. In an independent CIFAR-10 search, coupled-selected transformations uncover 51 top-1 changes versus 41 for axes. On 256 independent ImageNetV2/ConvNeXt-Tiny images and 16,384 transformed decisions at the prespecified scale $s=.40$, multiclass top-1 flip-prediction errors fall from 11.97% to 10.23% (paired improvement 1.74 percentage points; 95% interval [0.93, 2.61]). Directional finite differences are slightly more accurate (10.00%) at higher measured model-construction cost. These results connect first-order sampling interactions to margin reconstruction, decision prediction, and threat selection, without claiming finite-scale network certification.
