---
title: "Interpreting Speckle Effects Through Neuron Interventions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33632"
tags: ["SAR", "散斑", "神经元干预"]
---

# Interpreting Speckle Effects Through Neuron Interventions

用神经元干预分析SAR模型中的散斑效应，发现响应神经元并非修复关键。

[阅读原文](https://arxiv.org/abs/2611.33632)

## 内容

arXiv:2611.33632v1 Announce Type: cross
Abstract: Speckle, the multiplicative noise inherent to synthetic aperture radar (SAR) imaging, reduces the performance of pretrained SAR models. We use interpretability methods to examine its effects inside pretrained vision models. We identify neurons that respond selectively to speckle and test whether correcting their activations improves reconstruction. We study SARMAE, an Earth observation model pretrained on a million-scale SAR dataset. Synthetic scenes with known reflectivity allow us to measure recovery precisely. The model contains 38 speckle-selective neurons that track speckle's value distribution. Restoring these neurons to their clean values does not improve reconstruction. Activation patching across layers shows that the first MLP has the largest restoration and injection effects. Within this layer, a different set of 64 neurons recovers 44.1\% of the correlation loss on held-out scenes. When the speckle-selective neurons are held at their noisy values, 96.5\% of this gain remains, while holding the values of three decoder heads removes 37.4\%. In an ImageNet-pretrained MAE, restoration is most effective in the third MLP block. On manipulated Sentinel-1 and Capella images, the same 64 neurons also improve reconstruction, whereas for land-cover classification, only restoring the entire first MLP yields a clear gain. The neurons that respond most to speckle are therefore not the ones the model uses to recover the scene.
