---
title: "ObjectTwin: Training-Free Asset Verification for Captured Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35904"
tags: ["ObjectTwin", "资产验证", "数字孪生"]
---

# ObjectTwin: Training-Free Asset Verification for Captured Scenes

提出免训练、基于捕获对应关系的资产验证框架，在Replica与ScanNet上将留出视图选择的平均IoU遗憾降低55%。

[阅读原文](https://arxiv.org/abs/2610.35904)

## 内容

arXiv:2610.35904v2 Announce Type: replace
Abstract: An editable digital twin needs assets that faithfully represent the particular objects captured. Partial observations leave both unseen geometry and asset placement uncertain: several registrations can explain the available views while predicting different surfaces elsewhere. We introduce ObjectTwin, a training-free framework for capture-conditioned asset verification. It retains calibration-compatible alignments, checks observed surfaces and known free space, and carries the resulting range of evidence into acceptance, exclusion, or deferred inspection. Withheld observations evaluate each fixed decision. Across Replica and ScanNet, capture correspondence improves held-out asset selection over registered geometry, reducing mean IoU regret by 55% on shared candidate pairs. Across multiview reconstruction, amodal completion, and scene generation, surface-based selection identifies the best unseen-view candidate for 97.5% of shared test objects. Controlled edits verify sensitivity to visible errors and invariance to unobserved geometry. Compatible alignments also predict different unseen outcomes, while strong single-fit controls distinguish this sensitivity from gains in screening accuracy. Together, these experiments establish capture correspondence as a useful asset-selection signal and provide a reproducible framework for evaluating absolute quality and alignment-dependent decisions.
