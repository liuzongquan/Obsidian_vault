---
title: "Learning the Missing Derivative: Neural Multiple-Scattering Operators for Inverse Volume Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16650"
tags: ["神经算子", "逆体积渲染", "多重散射"]
---

# Learning the Missing Derivative: Neural Multiple-Scattering Operators for Inverse Volume Rendering

用神经算子预测多重散射场并在逆渲染中对齐求导，在逆问题轨迹上微调以改善导数一致性、减少优化漂移。

[阅读原文](https://arxiv.org/abs/2611.16650)

## 内容

arXiv:2611.16650v2 Announce Type: replace
Abstract: Reconstructing optically thick media from photographs requires modeling multiple scattering and its response to changes in extinction. Frozen-source tomography discards this derivative; differentiable path tracing estimates it through expensive, noisy sampling. We instead predict the multiple-scattering field with a neural operator and differentiate through it during inverse rendering, while computing transmittance and single scattering directly. A further challenge arises during optimization: an operator that predicts the field accurately on held-out media can still produce poor derivatives at the density states visited by the optimizer. We address this by fine-tuning on states generated during inversions driven by the operator, using Monte Carlo scattering-field supervision. On held-out optically thick clouds, our method improves relighting over frozen-source tomography at equal time and outperforms differentiable path tracing given substantially more time. Training on inversion trajectories also improves derivative alignment at visited states and reduces optimization drift.
