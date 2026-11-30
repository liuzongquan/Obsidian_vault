---
title: "Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35787"
tags: ["LP-GAN", "对抗微调", "潜变量先验"]
---

# Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning

提出潜先验GAN，冻结预训练潜生成器并仅对抗微调解码器，五次迭代即改善生成质量。

[阅读原文](https://arxiv.org/abs/2611.35787)

## 内容

arXiv:2611.35787v1 Announce Type: cross
Abstract: Modern latent generative models learn strong generative structure through stable, non-adversarial training objectives in their latent generators. Their success changes a key premise of adversarial generation: this structure need no longer be learned from scratch through adversarial optimization, but can instead be inherited from a pretrained model. We refer to this inherited generative structure, comprising the learned generation-time latent distribution and pretrained latent-to-image decoding knowledge, as the latent prior. We introduce Latent Prior GANs (LP-GANs), which repurpose adversarial learning from discovering generative structure to targeted generation-time decoder finetuning. LP-GANs freezes the pretrained latent generator and adversarially optimizes its decoder on generation-time latents, directly correcting the decoder train-generation mismatch: conventional decoders are optimized on reconstruction latents but deployed on generated latents. The reconstruction and perceptual losses require paired images, which generated latents do not provide, so we construct intermediate latents that still correspond to a real image. We show that across four latent generators of varying size, five epochs of adversarial adaptation are enough to improve generation quality over the pretrained model. We hope this makes adversarial training cheaper when strong pretrained models are already available.
