---
title: "Superposition and Adversarial Robustness Under Controlled Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00222"
tags: ["叠加", "对抗鲁棒性", "尺度效应"]
---

# Superposition and Adversarial Robustness Under Controlled Scale

重新审视叠加与对抗鲁棒性，发现尺度可解释部分指标分歧。

[阅读原文](https://arxiv.org/abs/2612.00222)

## 内容

arXiv:2612.00222v1 Announce Type: cross
Abstract: Two published measures disagree on how adversarial training affects superposition, one finding that it falls and the other that it rises; each is used to judge the degree to which robust models are interpretable. Since adversarial training changes the size of weights and activations, and each measure responds to size, we investigate the role of scale, with a global rescale of activations to a common norm and a preregistered decision rule. In a toy model, a norm-matched weight penalty is at least as robust as adversarial training, so the fall of both weight measures is a scale artifact; on twenty CIFAR-10 ResNet-18s, the effective feature count still rises under the rescale, with its slope reduced by only 9.5%, and the normalized TopK error also rises, opposite to its published fall. Scale thus explains the fall of the toy's weight measures but not the rise in the effective count, which reads breadth of activity rather than stored features; as the TopK error falls on released ImageNet ResNet-18s (preliminary), the disagreement appears to depend on the model set more than the measure, and activation measures should be reported with and without the rescale.
