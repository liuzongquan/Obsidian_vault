---
title: "CRoCoDiL: Continuous and Robust Controlled Diffusion for Language"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.20210"
tags: ["CRoCoDiL", "连续扩散", "LLaDA"]
---

# CRoCoDiL: Continuous and Robust Controlled Diffusion for Language

CRoCoDiL将掩码扩散接地到连续句级语义空间，在LLaDA上提升生成质量并加速采样超10倍。

[阅读原文](https://arxiv.org/abs/2603.20210)

## 内容

arXiv:2603.20210v4 Announce Type: replace-cross
Abstract: Masked Diffusion Models (MDMs) provide an efficient non-causal alternative to autoregressive generation but often struggle with token dependencies and semantic incoherence due to their reliance on discrete marginal distributions. We address these limitations by shifting the diffusion process into a continuous sentence-level semantic space. We propose CRoCoDiL (Continuous and Robust Conditioned Diffusion for Language), a unified fine-tuning approach that jointly trains an encoder-demasker architecture, grounding the MDM demasking in continuous latent representations. This leads to the formation of a novel autoencoder in which decoding is obtained by an MDM algorithm. Relying on the same framework, we introduce two unconditional text synthesis algorithms: Continuous-Then-Discrete (ConThenDisc), a hybrid-diffusion approach that first generates latent representations in continuous space and then decodes these to tokens via an MDM, and Continuous-Within-Discrete (ConWithinDisc), a multi-diffusion strategy that refines latent representations throughout the discrete sampling process. Experiments using LLaDA show that our methods achieve superior generation quality and more than 10x faster sampling speeds in an unconditional setting.
