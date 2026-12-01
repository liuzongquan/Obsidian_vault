---
title: "Diffeomorphic Motion Priors For Robust Cell Tracking in Dense, Non-Linear Migration Regimes: A Kalman-LDDMM framework"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40878"
tags: ["细胞追踪", "LDDMM", "卡尔曼滤波"]
---

# Diffeomorphic Motion Priors For Robust Cell Tracking in Dense, Non-Linear Migration Regimes: A Kalman-LDDMM framework

提出卡尔曼滤波与LDDMM形变先验结合的细胞追踪框架，提升密集非线性迁移场景MOTA。

[阅读原文](https://arxiv.org/abs/2611.40878)

## 内容

arXiv:2611.40878v1 Announce Type: new
Abstract: Automated cell tracking in time-lapse microscopy enables systematic analysis of RBC hemodynamics, rheology, and microvascular transit. Tracking pipelines in high-throughput microfluidic systems are largely constrained by reliable state estimation under severe shape deformation and robust data association in dense flow fields. Existing methods based on nearest-neighbor and constant-velocity motion models fail in densely packed populations, where hydrodynamic interactions and shear forces induce non-linear, non-rigid trajectories. We present a principled tracking framework that couples a Kalman filter for recursive Bayesian state estimation with a diffeomorphic deformation field estimated using Large Deformation Diffeomorphic Metric Mapping (LDDMM) to construct an image-informed flow prior. LDDMM registration solves a geodesic flow optimization over the group of diffeomorphisms to estimate a smooth, invertible, topology-preserving deformation between consecutive frames as RBCs squeeze through microchannels. Unlike nucleated somatic cells, mature RBCs are non-proliferative and move passively; thus, LDDMM is leveraged exclusively to map non-rigid morphology shifts across frames rather than topological division events. Integrating this fluid-deformation motion prior to bias state prediction, our approach substantially improves Multiple Object Tracking Accuracy (MOTA) for densely populated sequence(Slits dataset) from 33.8% to 55.3% and reduce identity switched by over 44% relative to a nearest-neighbor baseline, while maintaining identical localization precision (MOTP), and for less densely populated sequence(U-Shaped Channel dataset), MOTA score improved from 56.6% to 58.0% and reduced identity switches by 33.4%, without any MOTP changes. As migration dynamics become non-linear and migration becomes dense, performance gains from the diffeomorphic prior become increasingly pronounced.
