---
title: "MedicalDPO: Multi-Objective Direct Preference Optimization for CT to PET Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21098"
tags: ["MedicalDPO", "CT转PET", "偏好优化"]
---

# MedicalDPO: Multi-Objective Direct Preference Optimization for CT to PET Translation

将同一CT条件下多候选PET的质量层级自动转为偏好监督，联合布朗桥扩散训练，LPIPS/SSIM等指标提升。

[阅读原文](https://arxiv.org/abs/2611.21098)

## 内容

arXiv:2611.21098v1 Announce Type: new
Abstract: CT-to-PET synthesis estimates functional PET images from anatomical CT scans for auxiliary analysis, representation pretraining, and missing-modality completion. Brownian Bridge diffusion models can produce multiple PET candidates of different quality under the same CT condition, exposing an intra-condition quality hierarchy. Candidate quality spans complementary spatial, structural, and intensity dimensions, while DPO-only fine-tuning may compromise absolute synthesis fidelity. We propose MedicalDPO which converts this hierarchy into preference supervision automatically constructed from paired CT-PET training data. Multiple candidates are ranked across the three fidelity dimensions, and strict cross-metric verification retains preferred-rejected pairs with consistent quality separation. Relative denoising-error preference optimization is jointly trained with the original Brownian Bridge objective to anchor the pretrained CT-to-PET mapping, while condition-balanced multi-pair rotation distributes preference supervision across CT conditions. Experiments on BBDM and CPDM show improvements across LPIPS, MAE, SSIM, and PSNR. Further analyses demonstrate metric complementarity and clear pair separation, while ablations show that the original training objective prevents the substantial degradation caused by DPO-only fine-tuning.
