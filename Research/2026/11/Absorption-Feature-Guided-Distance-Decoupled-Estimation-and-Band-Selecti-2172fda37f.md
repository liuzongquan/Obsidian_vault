---
title: "Absorption-Feature-Guided Distance-Decoupled Estimation and Band Selection for LWIR Hyperspectral Passive Ranging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31824"
tags: ["ADER", "高光谱测距", "波段选择"]
---

# Absorption-Feature-Guided Distance-Decoupled Estimation and Band Selection for LWIR Hyperspectral Passive Ranging

利用大气吸收特征将距离与温度发射率解耦估计，20波段版本与激光雷达平均偏差0.40米。

[阅读原文](https://arxiv.org/abs/2606.31824)

## 内容

arXiv:2606.31824v2 Announce Type: replace
Abstract: In long-wave infrared (LWIR) hyperspectral observations, atmospheric absorption imprints distance-dependent spectral signatures on observed radiance, enabling passive ranging. However, these signatures are nonlinearly coupled with target temperature, material emissivity, and path radiance, making distance inversion ill-posed. Existing methods rely on full-band measurements and pixel-wise joint optimization of distance, temperature, and emissivity, resulting in high computational cost. We propose an Absorption-Guided Distance-Decoupled Estimation and Refinement (ADER) framework that exploits sharp atmospheric absorption structures for efficient ranging. ADER represents material emissivity with B-spline control points under a spectral-smoothness prior to suppress overfitting to absorption structures. Using ozone-absorption cues to identify reflected downwelling radiance, ADER classifies pixels as emission-dominant or reflection-dominant. For emission-dominant pixels, it compensates for path radiance and transmittance and estimates distance by one-dimensional minimization of an absorption residual. For reflection-dominant pixels, it refines the initial estimate using the complete radiative model with downwelling-radiance compensation. A greedy band selection strategy based on multi-scene effective Fisher information reduces spectral redundancy while preserving distance information. Real-scene experiments show that, in a representative LiDAR-referenced grass region, full-band and 20-band ADER yield mean distance deviations of 0.20 m and 0.40 m from LiDAR, respectively, and achieve approximately 130x and 179x speedups over the reproduced hyperspectral baseline.
