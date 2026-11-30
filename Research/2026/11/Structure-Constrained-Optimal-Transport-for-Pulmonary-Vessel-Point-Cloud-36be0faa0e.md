---
title: "Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37901"
tags: ["最优传输", "肺血管配准", "CT配准"]
---

# Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT

提出结构约束的最优传输配准方法，对肺血管点云分结构求解OT，结节配准误差由2.73mm降至2.49mm。

[阅读原文](https://arxiv.org/abs/2611.37901)

## 内容

arXiv:2611.37901v1 Announce Type: new
Abstract: Deformable registration of longitudinal chest CT is essential for tracking pulmonary nodules and assessing disease progression, where the pulmonary vessels provide a dense, physiologically meaningful set of correspondences for recovering respiratory motion. Optimal transport (OT) frames deformable registration as a distribution-matching problem, establishing correspondence between two point sets through a transport plan, and thus offers an alternative to intensity- and learning-based registration. We adopt a training-free Iterative OT formulation that aligns vessel centerline point clouds through a smooth polynomial warp, alternating between an OT correspondence step and a warp-fitting step. However, when different vascular structures, such as pulmonary arteries and veins, are registered as a single combined point cloud, the OT plan suffers from anatomically invalid cross-structure correspondence that degrades the fitted deformation. To address this, we propose a structure-constrained correspondence approach. At each iteration, we solve a separate OT within each anatomical structure, while fitting a single shared deformation jointly to all structures. On 308 intra-patient pairs from 207 National Lung Screening Trial subjects, the method significantly reduces nodule target registration error (TRE) at both point budgets (p<0.001). At a budget of 1000 points, it lowers nodule TRE from 2.73 to 2.49 mm (8.8%), raises lung Dice from 0.9516 to 0.9537 and vessel Dice from 0.7426 to 0.7497, and converges in fewer iterations (42.2 to 27.9) while reducing fit time from 1.46 to 0.93 seconds. By restricting the transport to anatomically valid, smaller subproblems, the method is more accurate and faster than the combined baseline at equal point budget.
