---
title: "Root-Selecting Fixed-Point Inversion for Rectified Flows via Trajectory Straightness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17584"
tags: ["SelFix", "整流流", "反演"]
---

# Root-Selecting Fixed-Point Inversion for Rectified Flows via Trajectory Straightness

提出SelFix，按轨迹直线性选择不动点解，提升整流流反演与编辑质量。

[阅读原文](https://arxiv.org/abs/2606.17584)

## 内容

arXiv:2606.17584v2 Announce Type: replace
Abstract: Finding the initial noise that generates a given data sample, known as inversion, is a key component for downstream applications such as training-free image editing. Existing fixed-point inversion methods improve inversion accuracy by formulating each inversion step as a fixed-point problem, but they lack a principled mechanism for selecting among multiple fixed-point solutions that can arise in practice. We observe that different selections induce different inversion trajectories, leading to substantial variation in reconstruction and editing quality. For rectified flows, we further find that this variation is closely associated with trajectory straightness, motivating straightness as a principled selection criterion. We propose SelFix, a fixed-point inversion method that selects fixed-point solutions inducing straighter inverse trajectories while retaining convergence to an exact inverse root under standard local assumptions. Experiments on FLUX.1-dev and PIE-Bench show that SelFix improves fixed-point inversion, achieving stronger real-image reconstruction and better source-preserving prompt-based editing than prior inversion baselines. The code is available at https://github.com/seminkim/selfix .
