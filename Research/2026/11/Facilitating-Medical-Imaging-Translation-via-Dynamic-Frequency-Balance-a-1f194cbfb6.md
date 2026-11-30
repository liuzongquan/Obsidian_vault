---
title: "Facilitating Medical Imaging Translation via Dynamic Frequency Balance and Modality-Centered Knowledge Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.09441"
tags: ["医学图像翻译", "频域平衡", "扩散模型"]
---

# Facilitating Medical Imaging Translation via Dynamic Frequency Balance and Modality-Centered Knowledge Guidance

提出动态频率平衡与模态知识引导的医学图像翻译扩散方法，缓解高頻过拟合导致的解剖结构失真。

[阅读原文](https://arxiv.org/abs/2504.09441)

## 内容

arXiv:2504.09441v3 Announce Type: replace
Abstract: Multi-modal medical images play a crucial role in the precise and comprehensive clinical diagnosis. Diffusion model is a powerful strategy to synthesize the required medical images. However, existing approaches still suffer from the problem of anatomical structure distortion due to the overfitting of high-frequency information and the weakening of low-frequency information. Thus, we propose a novel method based on dynamic frequency balance and modality-centered knowledge guidance. Specifically, we first extract the low-frequency and high-frequency components by decomposing the critical features of the model using wavelet transform. Then, a dynamic frequency balance module is designed to adaptively adjust frequency for enhancing global low-frequency features and effective high-frequency details as well as suppressing high-frequency noise. To further overcome the challenges posed by the large differences between different medical modalities, we construct a modality-centered knowledge-guided mechanism that fuses the prior clinical modality-knowledge from a visual language model with visual features, to facilitate the generation of accurate anatomical structures. Experimental evaluations on multiple datasets show the proposed method achieves significant improvements in qualitative and quantitative assessments, verifying its effectiveness and superiority.
