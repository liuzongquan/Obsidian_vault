---
title: "MAD-HOI: Masked Autoregressive Diffusion for Generating Articulated Hand Object Interactions from Text"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.10162"
tags: ["MAD-HOI", "手物交互", "掩码自回归"]
---

# MAD-HOI: Masked Autoregressive Diffusion for Generating Articulated Hand Object Interactions from Text

提出MAD-HOI，以掩码自回归加扩散生成可变形手物交互序列，支持补全与终止预测。

[阅读原文](https://arxiv.org/abs/2608.10162)

## 内容

arXiv:2608.10162v3 Announce Type: replace
Abstract: Methods for text-based generation of hand-object interaction (HOI) sequences primarily focus on producing smooth, physically plausible trajectories. A truly utilitarian method should additionally support variable-length generation, composite motion sequences, motion completion and infilling, and reliable termination without compromising physical plausibility. Standard diffusion models for HOI generation are typically trained only for text-to-motion generation on atomic motions and require the motion length to be specified a priori. Autoregressive (AR) methods provide greater sequence-level flexibility, but commonly depend on discrete motion codes, which can lose contact-sensitive motion detail. To address these key limitations, we present a model performing Masked Autoregression with Diffusion for HOI generation (MAD-HOI). Our method starts by encoding hand and object motions in a continuous latent space while keeping them disentangled to maintain stream-wise control. This is followed by a masked autoregressive transformer to predict context features that condition a flow-matching head. MAD-HOI is capable of motion generation for atomic and composite articulated sequences, conditioned motion completion and infilling, as well as EOM (End of Motion) prediction from a single training objective. We provide comprehensive evaluations for these capabilities and benchmark our method on the ARCTIC and GRAB datasets. Our experiments show that MAD-HOI achieves the strongest text-motion alignment and distributional generation quality against baselines on both ARCTIC and GRAB, while maintaining competitive geometric accuracy and physical plausibility.
