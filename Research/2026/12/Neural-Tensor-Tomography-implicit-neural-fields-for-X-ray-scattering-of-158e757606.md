---
title: "Neural Tensor Tomography: implicit neural fields for X-ray scattering of nanostructured materials"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00272"
tags: ["NeTT", "隐式神经场", "X射线散射"]
---

# Neural Tensor Tomography: implicit neural fields for X-ray scattering of nanostructured materials

将X射线散射张量断层重建重写为隐式神经场训练，缓解缺失楔形并减少投影数，在多个体模与实验数据上匹配或超越基线。

[阅读原文](https://arxiv.org/abs/2612.00272)

## 内容

arXiv:2612.00272v1 Announce Type: cross
Abstract: Small- and wide-angle X-ray scattering tensor tomography recovers non-destructively the orientation of nanostructure inside macroscopic samples, such as collagen fibrils in bone. Three barriers limit their routine use. First, the goniometer cannot reach all sample orientations, which leaves a missing wedge that no measurement constrains. Second, dense angular sampling is costly and time-consuming, so the number of projections, and hence the reconstruction quality, is traded against beamtime. Third, existing algorithms do not perform well across samples, and the lack of a ground truth limits an objective comparison. In this paper, we use computer-vision machinery to address these barriers by recasting the reconstruction as the training of an implicit neural field. Neighboring voxels share the parameters of a network, so directions constrained at one voxel inform the unmeasured directions of its neighbors, which mitigates the missing wedge and lets fewer projections suffice. One configuration, with no symmetry assumption, replaces the choice among algorithms. The resulting method, NeTT, matches or improves on all baselines from \texttt{mumott} on three phantoms with ground truth and four experimental datasets, lowers the orientation error on every phantom, also against baselines with tuned regularization, and reaches the best baseline's accuracy with a fraction of the projections.
