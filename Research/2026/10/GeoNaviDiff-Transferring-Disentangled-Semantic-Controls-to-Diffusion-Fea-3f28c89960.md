---
title: "GeoNaviDiff: Transferring Disentangled Semantic Controls to Diffusion Features via Local Riemannian Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26091"
tags: ["GeoNaviDiff", "语义解耦编辑", "黎曼导航"]
---

# GeoNaviDiff: Transferring Disentangled Semantic Controls to Diffusion Features via Local Riemannian Navigation

论文提出GeoNaviDiff无监督跨空间框架，将StyleSpace解耦干预迁移为扩散h空间局部黎曼轨迹实现真实图像语义编辑。

[阅读原文](https://arxiv.org/abs/2610.26091)

## 内容

arXiv:2610.26091v1 Announce Type: new
Abstract: Disentangled real-image manipulation requires factor-specific semantic control while preserving image fidelity and non-target content. StyleSpace $S$ provides interpretable controls but is limited by GAN inversion, whereas diffusion models offer stronger image realization without an explicit factorized control basis. We introduce GeoNaviDiff, an unsupervised cross-space framework that transfers disentangled StyleSpace interventions to local Riemannian trajectories in diffusion $h$-space. GeoNaviDiff constructs reconstruction-decoupled supervision by extracting a spherical Log-map tangent from a matched StyleGAN reconstruction-edit pair and parallel-transporting it to the real-image diffusion state. A shared, factor-conditioned Navigator predicts this tangent at inference, while norm-preserving geodesic realization and source-anchored rollout stabilize the reverse process without edited references or factor-specific models. Experiments across multiple datasets show that GeoNaviDiff outperforms the compared methods in fidelity, factor selectivity, edit locality, and trajectory smoothness.
