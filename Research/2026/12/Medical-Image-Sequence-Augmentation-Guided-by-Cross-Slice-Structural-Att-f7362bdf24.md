---
title: "Medical Image Sequence Augmentation Guided by Cross-Slice Structural Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01043"
tags: ["ArcMFA", "医学图像增强", "胶质瘤分级"]
---

# Medical Image Sequence Augmentation Guided by Cross-Slice Structural Attention

提出ArcMFA，用跨切片结构注意力选择弧线并引导局部形变增强医学序列，在胶质瘤分级中验证编辑与预测效果。

[阅读原文](https://arxiv.org/abs/2612.01043)

## 内容

arXiv:2612.01043v1 Announce Type: new
Abstract: Augmenting an ordered medical image sequence requires deciding where a structure can be deformed across slices and which of its possible variations to add to a training cohort. A visible displacement in one patient may have little effect on the variation of a feature across patients. We introduce Arc-guided Moment Feedback Augmentation (ArcMFA), which couples these decisions. Cross-slice structural attention selects corresponding arcs on region boundaries, internal interfaces and intensity transitions. Control points on the selected arcs jointly determine a local deformation on each slice, with neighboring displacements coupled by physical distance. For a single patient, a signed displacement specifies the desired change. For a labeled cohort, the generator measures a feature on each edited sequence and uses the discrepancy from the target within-class mean and variance to guide the next choice of site, direction and amplitude. Experiments on glioma grading examine whether the edits reach the classifier input, how closely the cohort approaches its targets, and whether the edits improve prediction on held-out patients. ArcMFA produced spatially coherent local deformations along corresponding structures in adjacent slices.
