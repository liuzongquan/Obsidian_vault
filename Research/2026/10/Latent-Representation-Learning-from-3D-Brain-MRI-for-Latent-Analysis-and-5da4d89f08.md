---
title: "Latent Representation Learning from 3D Brain MRI for Latent Analysis and Prediction in Multiple Sclerosis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.00051"
tags: ["InfoVAE-Med3D", "脑MRI", "多发性硬化"]
---

# Latent Representation Learning from 3D Brain MRI for Latent Analysis and Prediction in Multiple Sclerosis

将InfoVAE适配到3D脑MRI学习潜在表征，用于脑龄与多发性硬化SDMT评分预测，性能优于其他VAE变体。

[阅读原文](https://arxiv.org/abs/2510.00051)

## 内容

arXiv:2510.00051v2 Announce Type: replace-cross
Abstract: Neurological diseases can cause significant cognitive impairment, yet linking brain structure to cognitive function remains challenging due to the limitations of conventional methods and the black-box nature of deep learning. We propose InfoVAE-Med3D, an adaptation of InfoVAE for three-dimensional brain MRI that learns informative latent representations by relaxing the mutual information regularization penalty between inputs and latent representations. We evaluated the method on a healthy control (HC) dataset (\(n=6{,}503\)) with age and sex information and a multiple sclerosis (MS) dataset (\(n=916\)) with age, sex, and Symbol Digit Modalities Test (SDMT) scores. Two-dimensional visualizations revealed sex-related clustering and smooth transitions in grey and white matter volumes. Removing the mutual information regularization penalty generally improved MRI reconstruction and brain age and SDMT prediction using support vector regression, outperforming other variational autoencoder variants and achieving competitive performance with deep learning predictors, particularly on the MS dataset. InfoVAE-Med3D provides informative latent representations for investigating brain-related characteristics and supports latent-space analysis and imaging biomarker discovery for cognitive impairment, particularly in MS.
