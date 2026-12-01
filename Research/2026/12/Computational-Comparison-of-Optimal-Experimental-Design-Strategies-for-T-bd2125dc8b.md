---
title: "Computational Comparison of Optimal Experimental Design Strategies for Two- and Three-Dimensional Lung Electrical Impedance Tomography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38687"
tags: ["电阻抗成像", "实验设计", "肺EIT"]
---

# Computational Comparison of Optimal Experimental Design Strategies for Two- and Three-Dimensional Lung Electrical Impedance Tomography

比较二维与三维肺部电阻抗成像的最优实验设计策略，并行计算获24.2倍加速。

[阅读原文](https://arxiv.org/abs/2611.38687)

## 内容

arXiv:2611.38687v1 Announce Type: cross
Abstract: Optimal experimental design (OED) in electrical impedance tomography (EIT) seeks informative current-injection and voltage-measurement configurations for conductivity reconstruction. This paper investigates two computational strategies for two- and three-dimensional lung EIT. Algorithm 1 minimises an empirical Bayesian reconstruction risk through bilevel optimisation. In a 2D numerical example involving 200 iterations and 45 samples, parallel MATLAB execution on three Broadwell HPC nodes equipped with Intel Xeon E5-2680 v4 processors reduced the computational time from 944 to 39 minutes, achieving an observed 24.2-fold speedup. Algorithm 2 addresses 3D EIT through a two-stage optimisation procedure. First, optimal current-drive patterns are determined by evaluating their ability to distinguish simulated inhalation and exhalation conductivity states, leading to the selection of 16 informative electrodes from an initial configuration of 64 electrodes arranged in four rings. Second, linearly independent voltage measurements are selected using a procedure adapted from Borsic et al. [7]. The resulting measurement protocols are further evaluated using the truncated condition number of the transfer-impedance Jacobian. Numerical reconstructions of a cylindrical model containing two lung-like inclusions demonstrate that the optimised measurement protocol preserves reconstruction quality comparable to that obtained with a conventional protocol. The study highlights the potential of computational optimisation for identifying informative measurement configurations in 2D and 3D lung EIT.
