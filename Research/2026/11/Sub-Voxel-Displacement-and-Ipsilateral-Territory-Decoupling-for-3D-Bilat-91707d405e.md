---
title: "Sub-Voxel Displacement and Ipsilateral Territory Decoupling for 3D Bilateral Coronary Artery Tree Reconstruction in Cardiac CT Angiography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05900"
tags: ["冠脉重建", "CCTA", "双侧解耦"]
---

# Sub-Voxel Displacement and Ipsilateral Territory Decoupling for 3D Bilateral Coronary Artery Tree Reconstruction in Cardiac CT Angiography

提出五阶段框架，从CCTA重建亚体素双侧冠状动脉树并解耦左右冠脉区域。

[阅读原文](https://arxiv.org/abs/2610.05900)

## 内容

arXiv:2610.05900v4 Announce Type: replace
Abstract: Reconstructing topologically complete, sub-voxel-accurate 3D bilateral coronary artery trees from cardiac CT angiography (CCTA) requires simultaneously recovering continuous centerline trajectories and separating dense left/right coronary territories without cross-ostial collisions. We present a five-stage tubular drift and ipsilateral territory decoupling framework (M1-M5). Stage M1 pairs a 398,843-parameter multi-scale 3D pyramid encoder with a four-head tubular field network predicting vesselness probability, signed tubular boundary distance, unit tangent vectors, and continuous 3D centripetal displacement vectors. Stage M2 introduces recall-preserving multi-task optimization with 7-group AdamW parameter decoupling, L2-SP backbone regularization, and per-step anchor shrinkage. Stage M3 calibrates cylindrical Valsalva-sinotubular-junction wall coordinates and native-resolution orifice contact expectations for robust left and right ostial rooting. Stage M4 constructs a scalar-potential-weighted minimum-cost arborescence followed by normal-plane cross-sectional pullback and centripetal trajectory pruning. Stage M5 enforces coverage-guarded ipsilateral-field-coupled bilateral collision reduction and subtree handover. Across a 14-case held-out development cohort (Dev-14, 17-arm forward incremental build and 9-arm leave-one-out ablation) and an independent 50-case out-of-sample evaluation cohort (OOS-50) benchmarked against seven external architectures (nnU-Net, 3D UX-Net, Swin-UNETR, MedNeXt, CS2-Net, clDice-UNet, and Point-UNet), M1-M5 reduces bilateral chamfer distance on Dev-14 from 3.4381 mm to 2.2759 mm and achieves 2.7671 mm on OOS-50 with 7.11% bilateral collision rate and 79.7% distal branch completeness.
