---
title: "Resolution-free neural surrogates for geometric parameterization and mapping with spatially varying fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28551"
tags: ["神经代理", "几何映射", "准共形"]
---

# Resolution-free neural surrogates for geometric parameterization and mapping with spatially varying fields

提出分辨率无关神经代理，用几何约束学习空间变化场诱导的映射。

[阅读原文](https://arxiv.org/abs/2605.28551)

## 内容

arXiv:2605.28551v3 Announce Type: replace
Abstract: Many imaging problems require computing spatial transformations induced by spatially varying intensity, feature, or density fields. Canonical examples include distortion correction, deformable image registration, atlas-based segmentation, and deformation-driven image analysis. These tasks can be formulated as geometric mapping problems in which the transformation is constrained to preserve local structure, control boundary behavior, or regulate angular distortion. Such formulations typically lead to variational models, diffusion processes, or elliptic partial differential equations. However, repeatedly solving high-resolution systems becomes computationally expensive when the underlying parameter fields vary across instances. In this work, we propose a resolution-free neural surrogate for geometric parameterization and mapping problems. Given a spatially varying parameter field $p:\Omega\to\mathbb{R}^m$ and grid nodes $\{x\_i\}\_{i=1}^N\subset\Omega$, the model predicts mapped locations $\{u(x\_i)\}\_{i=1}^N$ on structured grids of different sizes without retraining. To avoid dependence on a fixed grid, we use a multi-resolution geometric encoding strategy that conditions the network on coordinate-augmented samples of the parameter field. The model is trained without labeled solution data by enforcing geometry-aware constraints derived from variational energies, diffusion-based density equalization, and quasi-conformal theory. Experimental results on quasi-conformal mapping and density-equalizing mapping problems are presented to demonstrate the effectiveness of our proposed method.
