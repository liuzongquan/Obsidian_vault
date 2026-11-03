---
title: "InSARFlow: Riemannian Flow Matching for Interferometric SAR"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00003"
tags: ["InSARFlow", "黎曼流匹配", "干涉图去噪"]
---

# InSARFlow: Riemannian Flow Matching for Interferometric SAR

InSARFlow在环面流形上做黎曼流匹配，实现干涉图生成与相位去噪并优于基线。

[阅读原文](https://arxiv.org/abs/2611.00003)

## 内容

arXiv:2611.00003v1 Announce Type: cross
Abstract: Interferometric synthetic aperture radar (InSAR) enables the analysis of topological changes in natural sites or urban areas. This technique operates by recovering the surface displacement from the study of the phase difference (interferogram) between two or multiple SAR images of the same scene at different times. In practice, the use of phase denoising algorithms is necessary to extract relevant information from the interferograms, which motivated numerous developments in the past decade. Due to the inherent periodicity of phases, interferograms can naturally be represented as points on a Riemannian manifold (specifically, the flat torus). This strong prior knowledge motivates the design of learning-based methods that respect the interferogram's intrinsic geometric constraints. Building on this observation, this paper introduces InSARFlow: a generative modeling framework for the denoising and generation of interferograms. Unlike conventional deep learning approaches formulated in Euclidean spaces, which may violate phase periodicity and produce invalid estimates, this method leverages Riemannian flow matching to learn distributional transports directly on the torus. The interest of this approach is demonstrated on two use cases: (1) realistic interferogram generation, in which we model the transport between uniform noise on the torus to real-world interferograms; (2) interferogram denoising, where InSARFlow transports noisy interferograms to their denoised counterparts. Extensive experiments on a controlled synthetic dataset validate the effectiveness of InSARFlow for interferogram denoising. The proposed approach consistently outperforms studied baselines, highlighting the benefits of geometry-aware learning on the torus. Code and weights available at https://github.com/lebellig/insarflow.
