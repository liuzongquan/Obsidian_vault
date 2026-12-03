---
title: "TWICE: Traceable Watermarking and Image Cloaking against Generative Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03810"
tags: ["TWICE", "水印", "图像隐身"]
---

# TWICE: Traceable Watermarking and Image Cloaking against Generative Editing

提出TWICE双保护框架，低频嵌水印高频加扰动，兼顾编辑干扰与编辑后可追溯，且跨编辑模型泛化。

[阅读原文](https://arxiv.org/abs/2612.03810)

## 内容

arXiv:2612.03810v1 Announce Type: new
Abstract: Recent advances in generative image editing enable flexible, high-quality manipulation but also raise concerns about content integrity and ownership verification, motivating protection that disrupts editing while preserving ownership evidence regardless of the disruption outcome. However, watermarking and perturbation-based defenses provide only one of these capabilities separately and may interfere when naively combined. We propose TWICE (Traceable Watermarking and Image Cloaking against Generative Editing), a dual-protection framework that unifies editing disruption and post-editing traceability. TWICE embeds watermarks into stable low-frequency components and allocates adversarial perturbations to high-frequency coefficients with weaker watermark residuals through an image-specific mask. A differentiable distortion layer further improves robustness to attacks, while spatial-frequency gradient coordination resolves local gradient conflicts and reinforces cooperative directions between the two objectives. Extensive experiments demonstrate that TWICE achieves a stronger balance between watermark recovery and editing disruption than existing baselines. TWICE also exhibits strong cross-model generalization from its SDv1.5-based surrogate to SDv2.1- and FLUX-based editors while maintaining both protections under image distortions, geometric transformations, and multi-stage attacks. Targeted removal experiments further show that when either signal is weakened, the other remains effective.
