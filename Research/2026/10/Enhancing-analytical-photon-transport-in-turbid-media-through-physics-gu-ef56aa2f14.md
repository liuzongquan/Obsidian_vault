---
title: "Enhancing analytical photon transport in turbid media through physics-guided neural network corrections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26917"
tags: ["光子传输", "物理引导", "残差学习"]
---

# Enhancing analytical photon transport in turbid media through physics-guided neural network corrections

用物理引导残差学习校正扩散近似，标量反射率RMSE降约62倍，数据效率显著提升。

[阅读原文](https://arxiv.org/abs/2610.26917)

## 内容

arXiv:2610.26917v1 Announce Type: cross
Abstract: Analytical methods provide rapid and computationally efficient predictions of light transport in turbid media, making them attractive for real-time and inverse applications. However, their accuracy is limited by the approximations and assumptions used to obtain tractable solutions. On the other hand, Monte Carlo (MC) simulation is widely regarded as the "gold standard" for modeling light transport in turbid media, but its high computational cost limits its use in applications requiring repeated forward evaluations. Here, we introduce a physics-guided residual learning framework that combines the computational efficiency of analytical modeling with the accuracy of MC simulation. As a representative case study, we consider the diffusion approximation (DA), which can exhibit systematic errors under relatively strong absorption, weak scattering, and imperfect boundary treatment. Given the absorption coefficient, scattering coefficient, and anisotropy factor, the corresponding DA prediction is incorporated as a physical prior, while the network learns only the residual between the analytical prediction and the MC reference. Across the evaluated optical-property range, the proposed framework reduces scalar-reflectance RMSE and spatially resolved reflectance RMSLE by factors of approximately 62 and 14, respectively, relative to the diffusion approximation. With only 1\% of the available training data, it achieves approximately 87\% and 93\% lower corresponding errors than a direct neural-network surrogate. These results demonstrate that learning corrections to an analytical physical baseline improves both prediction accuracy and data efficiency.
