---
title: "Reconstructing 3D+t Cardiovascular Flow From Sparse Planar Velocity Fields With Neural Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30775"
tags: ["神经场", "心血管血流", "4D Flow MRI"]
---

# Reconstructing 3D+t Cardiovascular Flow From Sparse Planar Velocity Fields With Neural Fields

提出平面感知神经场从稀疏平面速度场重建3D+t心血管流，并比较物理约束SIREN与MLP。

[阅读原文](https://arxiv.org/abs/2611.30775)

## 内容

arXiv:2611.30775v1 Announce Type: new
Abstract: Reconstructing time-resolved three-dimensional (3D+t) cardiovascular flow from sparse planar measurements is challenging because each plane observes only the two in-plane velocity components, on a small part of the volume. We propose a plane-aware neural-field framework that learns a continuous 3D velocity field from space and time coordinates through a per-plane projection, and then investigate the potential benefits of physics constraints. We evaluate the framework on computational aortic and aneurysm datasets, and on planes resampled from a real cardiac 4D Flow MRI scan. A plain multi-layer perceptron (MLP) was more accurate than classical radial basis function (RBF) interpolation on both computational datasets. For the aorta, a physics-constrained SIREN (PC-SIREN) reduced the rRMSE further to $0.3756$, compared with $0.4273$ for the plain MLP and $0.7256$ for RBF, and it was the most accurate model in every anatomical segment of the MRI data. For the aneurysms the plain MLP remained the most accurate model, with an rRMSE of $0.07$ to $0.16$ against $0.55$ to $0.71$ for PC-SIREN. Further experiments investigated scanning configuration, number of scans, and spatial resolution. These findings show that continuous neural fields can reconstruct volumetric cardiovascular flow from sparse planar measurements, and that physics constraints have to be matched to the flow.
