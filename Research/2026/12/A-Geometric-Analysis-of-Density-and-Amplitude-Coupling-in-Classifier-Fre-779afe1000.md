---
title: "A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05170"
tags: ["无分类器引导", "密度解耦", "SD3.5"]
---

# A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance

分析CFG同时改变样本密度与过饱和，提出D2-CFG正交投影解耦二者，高引导尺度下降低过饱和并改善FID。

[阅读原文](https://arxiv.org/abs/2612.05170)

## 内容

arXiv:2612.05170v1 Announce Type: new
Abstract: Classifier-Free Guidance (CFG) is an essential tool for conditional generation with diffusion and flow-matching models, but at the high guidance scales where prompt alignment is strongest, it has two side effects. First, it changes the density of the samples, i.e., their likelihood under the model, and with it their level of detail, so that density controls can no longer set the detail independently of guidance. Second, it oversaturates the image. We show that guidance directly changes the density only through its component along the conditional score and, as previously observed, oversaturates the image through its component along the clean-image estimate, which increases the amplitude of that estimate. Existing methods correct at most one of these components, and since the two directions are not orthogonal, correcting one after the other partly undoes the first. We therefore project the update orthogonally to both at once, which yields Density-Decoupled CFG ($\text{D}^2$-CFG), in which the guidance scale controls prompt alignment without directly changing the density, and a separate quantile parameter controls the sample density. We prove that the decoupling is exact for Gaussian data and verify it with exact likelihoods in linear diffusion models of ImageNet. At high guidance scales on SDXL and SD3.5, $\text{D}^2$-CFG reduces oversaturation while matching or slightly improving prompt alignment, and improves FID at the highest scales, with no additional network evaluations. On SD3.5, the projection must be paired with a spherical retraction that controls norm growth; the retraction accounts for most of the improvement, and the projection adds a smaller gain on top.
