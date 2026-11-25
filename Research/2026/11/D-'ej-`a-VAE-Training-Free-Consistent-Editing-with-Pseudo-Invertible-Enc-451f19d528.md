---
title: "D\\'ej\\`a-VAE: Training-Free Consistent Editing with Pseudo-Invertible Encoders and Latent Back-Projection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32501"
tags: ["Déjà-VAE", "一致性编辑", "潜空间"]
---

# D\'ej\`a-VAE: Training-Free Consistent Editing with Pseudo-Invertible Encoders and Latent Back-Projection

Déjà-VAE将VAE改造为伪可逆网络并结合小波反投影，免训练减少多次编辑的漂移。

[阅读原文](https://arxiv.org/abs/2611.32501)

## 内容

arXiv:2611.32501v1 Announce Type: new
Abstract: Consistency is essential to generative workflows: repeated processing should preserve information beyond the changes explicitly requested. In latent diffusion models, this requires stability both when moving between latent and pixel spaces and when applying successive edits. Autoencoding errors and unintended changes from the editing model can accumulate across these operations, progressively altering image structure, texture, and color. We introduce D\'ej\`a-VAE, a framework that combines exact autoencoding consistency with calibrated editing stabilization, without training or fine-tuning. Its autoencoding component converts a pretrained variational autoencoder into a surjective pseudo-invertible neural network, with a fixed gain balancing deviations from the pretrained encoder and decoder. The modified decoder $D'$ is an explicit nonlinear right inverse of the encoder $E'$, satisfying $E'(D'(z))=z$ by construction. Consequently, $D'$ is a reflexive generalized inverse: latent round trips preserve their input, up to numerical precision, and repeated image reconstruction is idempotent. To suppress editing drift, adaptive wavelet back-projection finds the closest latent to the editor's output in $\ell\_2$, subject to matching the previous latent on wavelet coefficients whose changes fall below calibrated thresholds. This correction is applied once per turn, with no additional network evaluations after calibration. Together, these components support workflows that remain in latent space or interleave generation with pixel-space operations and constraints. Tests across models and editing benchmarks show less drift than stock pipelines and dedicated consistency methods.
