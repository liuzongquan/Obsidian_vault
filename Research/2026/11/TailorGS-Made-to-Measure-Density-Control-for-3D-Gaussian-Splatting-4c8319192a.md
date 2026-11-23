---
title: "TailorGS: Made-to-Measure Density Control for 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31248"
tags: ["TailorGS", "3D高斯泼溅", "密度控制"]
---

# TailorGS: Made-to-Measure Density Control for 3D Gaussian Splatting

提出TailorGS，用覆盖度缩放探索与覆盖加权自蒸馏控制高斯数量；13场景少48%高斯匹配最佳PSNR。

[阅读原文](https://arxiv.org/abs/2609.31248)

## 内容

arXiv:2609.31248v2 Announce Type: replace
Abstract: 3D Gaussian Splatting reconstructs a scene from a set of posed photographs called the capture; Gaussian count affects reconstruction quality, storage, and rendering cost. How to select this number automatically across capture scales remains unresolved: density control techniques effective on standard benchmarks can leave larger captures with too few Gaussians to reconstruct fine details. We observe that the surface to represent, given by capture extent and resolution, is known before training, whereas the capacity needed to reconstruct its content depends strongly on the 3D optimization trajectory and becomes apparent during reconstruction. We introduce TailorGS, which unifies coverage-scaled exploration and coverage-weighted self-distillation under a non-redundant 3D scene coverage measure. Before training, TailorGS groups observed surface points into coarse voxels and shares each voxel's weight among views observing it from the same side. Combined with image resolution, these weights set a generous exploration cap that limits budget inflation from repeated observations. During the first 80% of training, TailorGS grows toward this cap. The resulting model serves as teacher for a single closed-form self-distillation step, balancing fidelity to its renderings against Gaussian count under the same coverage measure. The retained primitives are refined over the remaining 20% of training. On 13 standard scenes, TailorGS matches the mean PSNR of the best-performing evaluated baseline, LeGS, with 48% fewer Gaussians. On eight large captures, the same configuration automatically scales to larger models when necessary, achieving the highest mean PSNR across 13 evaluated baselines: 0.63 dB above the runner-up by allocating 2.8 times as many Gaussians.
