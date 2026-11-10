---
title: "DiffusedSplitFed: Latent Diffusion-based Obfuscation for Reconstruction-Resilient Split Federated Medical Image Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09954"
tags: ["DiffusedSplitFed", "潜扩散混淆", "分割联邦学习"]
---

# DiffusedSplitFed: Latent Diffusion-based Obfuscation for Reconstruction-Resilient Split Federated Medical Image Segmentation

在SplitFed切分点引入潜扩散模型混淆传输表征，在三个医学影像数据集上提升抗重建攻击能力。

[阅读原文](https://arxiv.org/abs/2611.09954)

## 内容

arXiv:2611.09954v1 Announce Type: cross
Abstract: Federated Learning (FL), Split Learning (SL), and Split Federated Learning (SplitFed) enable collaborative medical image analysis without sharing raw patient data. However, intermediate features and gradients exchanged during SplitFed training may reveal sensitive information through reconstruction attacks. To address this vulnerability, we propose \textbf{DiffusedSplitFed}, a SplitFed framework that integrates Latent Denoising Diffusion Models (LDDMs) at client--server split points to obfuscate transmitted representations while preserving segmentation performance. Three architectural variants (V1--V3) are developed using different combinations of dual conditioning and global feature fusion to investigate trade-offs among reconstruction resistance, segmentation accuracy, and computational complexity. Experiments on three medical imaging datasets (HAM10K, Blastocysts, and FHPsAOPMSB), supported by multiple independent runs and paired statistical analyses, demonstrate improved resistance to the evaluated image reconstruction attacks compared with Baseline SplitFed, while maintaining competitive segmentation performance. Comparisons with existing diffusion-based segmentation methods further demonstrate competitive segmentation accuracy under the evaluated settings. A conditional convergence analysis is also provided to characterize the effects of LDDM-induced gradient perturbations and local optimization on training. These findings highlight the potential of latent diffusion-based representation obfuscation for reconstruction-resilient collaborative medical image segmentation. The implementation is available at https://github.com/ChamaniS/DiffusedSplitFed.
