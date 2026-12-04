---
title: "SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05199"
tags: ["SARe++", "3D碎片重组", "纹理增强"]
---

# SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

提出外观感知3D碎片重组框架SARe++，结合纹理条件与重组强化微调提升装配质量。

[阅读原文](https://arxiv.org/abs/2612.05199)

## 内容

arXiv:2612.05199v1 Announce Type: new
Abstract: Real-world fragment reassembly often requires both surface appearance and assembly-level structural feedback. However, existing generative methods remain largely geometry-centric, leaving texture cues under-exploited. They also suffer from a mismatch between training and evaluation, as local denoising or flow-matching objectives only indirectly reflect the quality of the final assembled object. We present SARe++, an appearance-aware and reward-optimized framework for 3D fragment reassembly. To address the lack of large-scale textured fragment data, we construct a geometry-preserving texture augmentation pipeline that adds surface appearance while preserving the original geometry, poses, and structural annotations. We further introduce SARe-Tex, a query-aligned geometry-texture conditioning mechanism that extracts and fuses geometric and texture tokens at the same surface query locations, allowing appearance cues to directly condition a query-point rectified-flow generator. To align generation with final reassembly quality, we propose Reassembly Reinforcement Fine-Tuning (RRF), a forward-process reinforcement strategy that scores complete candidate assemblies and uses assembly-level rewards to update flow-based reassembly generators. Experiments show that SARe-Tex improves over geometry-only and multimodal baselines on augmented and native-texture datasets. RRF further improves multiple flow-based reassembly backbones, and the full model achieves the best overall performance across diverse fragment reassembly settings. These results demonstrate the complementary benefits of input-side appearance cues and output-side assembly feedback for robust 3D fragment reassembly.
