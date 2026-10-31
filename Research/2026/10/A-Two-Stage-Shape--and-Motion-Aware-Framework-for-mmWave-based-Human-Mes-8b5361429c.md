---
title: "A Two-Stage Shape- and Motion-Aware Framework for mmWave-based Human Mesh Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08530"
tags: ["毫米波雷达", "人体网格", "两阶段框架"]
---

# A Two-Stage Shape- and Motion-Aware Framework for mmWave-based Human Mesh Recovery

提出两阶段毫米波人体网格恢复框架，分离体素与结构重建，网格误差降9.1%且参数少10倍。

[阅读原文](https://arxiv.org/abs/2605.08530)

## 内容

arXiv:2605.08530v2 Announce Type: replace
Abstract: Millimeter-wave (mmWave) radar has emerged as a promising sensing modality for human perception, offering robustness under challenging environmental conditions and strong privacy preservation. However, recovering accurate 3D human meshes from radar is difficult for two reasons: radar tensors contain significant environmental clutter, and each frame observes only part of the body surface. These challenges demand opposite operations, removing measured energy that does not belong to the body versus inferring geometry the sensor never measured. Yet previous works typically entangle both within a single network, with the mesh objective as the main supervision. We instead reformulate radar-based mesh recovery as two explicitly supervised sub-problems. A signal-level separation stage isolates body-related voxels through coarse-to-fine localization and voxel-wise segmentation, trained with visibility derived voxel labels. A structure-level reconstruction stage then recovers the body from this partial observation using a dual-branch network that jointly models per-frame shape and inter-frame motion. Experiments show that our method reduces mesh error by up to 9.1% over the strongest baseline while using over 10 $\times$ fewer parameters. Source code can be found via https://github.com/haipham03/mmTSM-Mesh
