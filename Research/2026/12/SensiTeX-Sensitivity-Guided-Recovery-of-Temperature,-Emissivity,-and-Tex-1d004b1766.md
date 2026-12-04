---
title: "SensiTeX: Sensitivity-Guided Recovery of Temperature, Emissivity, and Texture from Thermal Hyperspectral Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05254"
tags: ["SensiTeX", "热高光谱", "TeX反演"]
---

# SensiTeX: Sensitivity-Guided Recovery of Temperature, Emissivity, and Texture from Thermal Hyperspectral Images

提出SensiTeX三阶段框架，从单张热高光谱图像恢复温度、发射率与纹理场。

[阅读原文](https://arxiv.org/abs/2612.05254)

## 内容

arXiv:2612.05254v1 Announce Type: new
Abstract: Thermal imaging enables passive perception day and night, yet observed radiance entangles temperature-emissivity-texture (TeX) fields, obscuring the rich physical information it carries. Existing model-based TeX recovery methods rely on manual spectral priors and auxiliary environmental measurements, while learning-based methods fail to fully exploit the underlying physics, limiting their recovery to indirect emissivity estimates under constrained spectral sampling. To address these challenges, we introduce SensiTeX, a sensitivity-guided, three-stage framework that integrates analytic estimation with learned priors. By using the thermal rendering model to estimate the scene-shared environmental source spectra and conditioning learned refinement on the radiative quantities governing TeX sensitivities, SensiTeX enables the first recovery of absolute TeX fields from a single thermal hyperspectral image (HSI). Motivated by local band interaction physics and emissivity smoothness, we introduce the Spectral Neighborhood Encoder (SNE), which aggregates neighboring spectral features using measured wavelength positions, enabling the same model to process varying band counts and wavelength grids. Experiments on real and simulated datasets demonstrate state-of-the-art joint TeX recovery, robustness to varying spectral sampling, and efficient inference. Additional qualitative results illustrate direct transfer across imaging systems to unseen objects.
