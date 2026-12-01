---
title: "A point-based residual Kolmogorov-Arnold network for haemodynamic parameter prediction under variable inflow conditions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39467"
tags: ["Point-ResKAN", "血流动力学", "KAN"]
---

# A point-based residual Kolmogorov-Arnold network for haemodynamic parameter prediction under variable inflow conditions

提出点云残差KAN代理模型预测颅内动脉瘤压力与速度场，实现亚秒级推理。

[阅读原文](https://arxiv.org/abs/2611.39467)

## 内容

arXiv:2611.39467v1 Announce Type: new
Abstract: Intracranial aneurysm rupture poses a serious clinical risk, and hemodynamic analysis provides valuable insights into aneurysm progression and rupture mechanisms. However, conventional computational fluid dynamics (CFD) simulations are computationally intensive, limiting rapid evaluation across patient-specific vascular geometries and multiple inflow conditions. We propose a neural-operator-inspired point-cloud surrogate (Point-ResKAN) for efficient prediction of pressure--velocity fields in intracranial aneurysms. Point-ResKAN employs two PointNet-style encoders to separately represent irregular vascular geometries and sampled inflow conditions. Within each encoder, residual Jacobi-based Kolmogorov--Arnold Network (ResKAN) layers combine nonlinear edge-wise Jacobi-polynomial mappings with a learnable affine residual path, facilitating feature propagation and stable latent representation learning. The resulting geometry and inflow representations are fused pointwise and projected onto the pressure--velocity field. Experiments on the Aneumo dataset show that Point-ResKAN achieves lower pressure and velocity prediction errors than the considered baselines for vascular geometries and inflow conditions unseen during training. Evaluation on the three-dimensional Ahmed-body benchmark further demonstrates the effectiveness of ResKAN for surface-pressure prediction. Once trained, Point-ResKAN provides sub-second inference while preserving the dominant spatial structures of the reference CFD fields, offering an accurate and computationally efficient surrogate for patient-specific hemodynamic analysis and parameterized three-dimensional flow prediction.
