---
title: "Multi-Rate Flow Matching for Point Cloud Upsampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20879"
tags: ["MRFM", "点云上采样", "流匹配"]
---

# Multi-Rate Flow Matching for Point Cloud Upsampling

提出多速率流匹配，按局部块自适应分配积分步数，PU1K与PUGAN上提升重建质量。

[阅读原文](https://arxiv.org/abs/2611.20879)

## 内容

arXiv:2611.20879v1 Announce Type: new
Abstract: Flow-matching point-cloud upsamplers refine sparse inputs into dense point clouds by integrating a learned velocity field with a fixed temporal discretization. However, local reconstruction requirements vary substantially across a shape, while a shared solver budget applies the same temporal resolution everywhere. We propose Multi-Rate Flow Matching (MRFM), a patch-adaptive framework that selects an integration budget for each local patch at inference time while keeping the learned velocity field frozen. MRFM relaxes the discrete budget into a continuous variable, optimizes it online through differentiable soft rollouts using an input-derived geometric fidelity objective, and projects the result back to a discrete budget for the final solver rollout. Experiments on PU1K and PUGAN show strong reconstruction quality, while matched-budget permutation and multi-factor analyses demonstrate that the benefit depends on patch-specific allocation rather than on the step distribution alone. MRFM is accuracy-oriented and intentionally uses additional test-time optimization to obtain more suitable local temporal resolutions.
