---
title: "Targeted Deep Regression - Initial Applications in Whole-Body Water-Fat MRI in UK Biobank"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35339"
tags: ["UK Biobank", "靶向回归", "MRI表型"]
---

# Targeted Deep Regression - Initial Applications in Whole-Body Water-Fat MRI in UK Biobank

提出针对解剖子区域拼图做深度回归的方法，用于UK Biobank水脂MRI肾/心体积与年龄估计。

[阅读原文](https://arxiv.org/abs/2610.35339)

## 内容

arXiv:2610.35339v1 Announce Type: new
Abstract: UK Biobank is a British clinical study which, in addition to large amounts of medical data collected, plans to include detailed Magnetic Resonance Imaging (MRI) examina- tions from 100,000 participants. The image data can be analyzed for example by auto- mated analysis with neural networks for image segmentation or classification to expand the collection of image-derived phenotypes for medical research. In this work, we pro- pose, present and evaluate a methodology that uses image-based regression to estimate numerical properties from the collected neck-to-knee water-fat MRI scans. It applies a ResNet50-style network to 2D multi-channel collages that represent targeted and study- specific anatomical sub-regions from the MRI scan. The targeted sub-region sampling is achieved by propagating manually defined subregions from a reference scan to the other >30,000 analyzed scans using image registration. The resulting collages can be compact while retaining high-resolution, for example by providing multiple slices of kidney tissue for a kidney volume regression network. This approach also enables group-wise saliency analysis that highlight image and anatomical regions used by the network for the pre- dictions. The method was applied for the regression endpoints of kidney volume, heart volume, and age. Predictive performance was found between R2 = 0.731-0.984 and the group-wise saliency maps were found to highlight medically relevant regions. We con- clude that the method can be used to standardize and restrict the information presented to a deep regression analysis pipeline, increasing information density and opening up a wide range of future medical inference studies.
