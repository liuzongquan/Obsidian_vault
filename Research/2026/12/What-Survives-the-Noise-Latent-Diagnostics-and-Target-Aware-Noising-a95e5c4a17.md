---
title: "What Survives the Noise? Latent Diagnostics and Target-Aware Noising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03758"
tags: ["TAN-VAE", "潜在扩散", "VAE"]
---

# What Survives the Noise? Latent Diagnostics and Target-Aware Noising

分析VAE潜在结构与生成质量关系，提出TAN-VAE对语义与细节目标差异化加噪，GenEval2与重建指标领先。

[阅读原文](https://arxiv.org/abs/2612.03758)

## 内容

arXiv:2612.03758v1 Announce Type: new
Abstract: Learning a variational autoencoder (VAE) for latent diffusion requires balancing faithful reconstruction with representations that are easy to generate. We analyze how latent spatial structure, spectral power, and semantic robustness relate to generation quality. The strongest tokenizers in our study share characteristic correlation and spectral profiles, and revisiting REPA-E shows that retaining noisy semantic alignment while removing its full generative branch improves downstream quality. These insights motivate TAN-VAE (Target-Aware Noising), which assigns stronger corruption to semantic alignment and milder corruption to detail preservation. The two targets thus impose different robustness requirements on a shared latent representation. Assigning cleaner inputs to the detail branch improves reconstruction while retaining noise robustness; allocation controls show gains in prompt following and FD-CLIP over shared-noise and semantic-only training. At 100K generator training steps under DiffusionBench, TAN-VAE outperforms 11 public VAE baselines on GenEval2 (62.35 AM) and both CLIP and DINOv2 Fr\'echet distances. It also ranks first or second on all reconstruction metrics across two evaluation datasets.
