---
title: "StateBind: Exposing the Symbol-to-State Binding Gap in Visual Measurement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28118"
tags: ["StateBind", "视觉测量", "符号绑定"]
---

# StateBind: Exposing the Symbol-to-State Binding Gap in Visual Measurement

构建StateBind-200，物理化候选值使三模型多数准确率由75.54%升至91.13%。

[阅读原文](https://arxiv.org/abs/2611.28118)

## 内容

arXiv:2611.28118v1 Announce Type: new
Abstract: Reliable vision systems should connect numerical claims to visible evidence. In visual measurement, this requires mapping candidate values to image-specific physical states. StateBind-200 augments 200 real images with human-refined local geometry and matched Numeric, Calibrated, and Physicalized interfaces. Across a 128-image held-out evaluation and 6,696 controlled calls, physicalizing identical candidates raises three-model majority accuracy from 75.54% to 91.13%, a source-image-balanced gain of +15.30 points. Calibration and additional reasoning leave most of the gap intact; target localization can succeed despite incorrect value-lattice binding, with a larger burden for two-endpoint ruler spans. An independent 40-image geometry audit yields a 0.08-tick median target discrepancy and preserves the main effect under disagreement sensitivity.
We further propose Factorial StateBind, a training-free selective verifier. Two VLMs propose target and lattice components, an independent VLM validates their evidence, and valid combinations are resolved deterministically. A precision mode selected on 69 development images combines component validity, four-way agreement, and state separation. Applied unchanged to held-out evaluation, this high-precision evidence gate reaches 91.67% candidate precision across 36/128 images (28.12%) and 9.68% of ordered cells. The results identify instance-specific symbol-to-state binding as a distinct reliability bottleneck and provide an interpretable evidence gate for numerical visual claims.
