---
title: "GRUN: Generalized Retinex Unfolding Network for Image Restoration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31690"
tags: ["GRUN", "Retinex分解", "图像复原"]
---

# GRUN: Generalized Retinex Unfolding Network for Image Restoration

提出广义Retinex展开网络GRUN，用内容与环境的双因子分解与退化感知耦合正则，在七类图像复原任务上用同一架构取得有竞争力结果。

[阅读原文](https://arxiv.org/abs/2611.31690)

## 内容

arXiv:2611.31690v1 Announce Type: cross
Abstract: Image restoration remains a fundamental challenge in low-level vision, requiring methods that handle diverse degradations while preserving scene structures and details. We revisit classical Retinex theory and propose a Generalized Retinex formulation that extends the illumination-reflectance decomposition into a Retinex-inspired content-environment factorization prior for image restoration. The key idea is to restore images using two learned factors: a content-dominant response (generalized reflectance) capturing scene properties and an environment-side response (generalized illumination) encoding task-dependent variations associated with the observed degradations. Based on this formulation, we develop GRUN (Generalized Retinex Unfolding Network), a MAP-guided deep unfolding framework that alternates reflectance restoration, illumination estimation, and progressive degradation inference across K stages with degradation-conditioned proximal operators. We further introduce a Degradation-aware Coupling Regularizer (DCR) that combines mutual information minimization, gradient decorrelation, and scale anchoring to promote complementary content-environment factor representations. Experiments on seven image restoration tasks, including denoising, dehazing, deraining, low-light enhancement, deblurring, underwater enhancement, and backlit enhancement, demonstrate competitive results on multiple benchmarks using the same architecture with task-specific weights. Moreover, the proposed Generalized Retinex design can be integrated into existing restoration methods, demonstrating its cross-architecture applicability. Code will be released.
