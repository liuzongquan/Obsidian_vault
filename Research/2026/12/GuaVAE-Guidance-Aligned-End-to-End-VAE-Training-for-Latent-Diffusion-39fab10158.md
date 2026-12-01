---
title: "GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41506"
tags: ["GuaVAE", "VAE调优", "潜扩散"]
---

# GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion

提出GuaVAE，用CFG增强的DiT特征端到端调优VAE，改善潜扩散生成质量。

[阅读原文](https://arxiv.org/abs/2611.41506)

## 内容

arXiv:2611.41506v1 Announce Type: new
Abstract: Recent studies have demonstrated that pretrained visual encoders such as DINO can help to improve latent spaces for diffusion modeling. However, these approaches depend on an external representation model. We investigate whether diffusion transformers (DiTs) themselves can provide supervision for learning better latent spaces through VAE tuning. Prior work has shown that classifier-free guidance (CFG) can enhance internal DiT features, making them effective targets for representation alignment during training. We introduce GuaVAE, an end-to-end VAE tuning method that extends this objective to the VAE encoder. To encourage the VAE to learn a more generation-friendly latent space, we align a trainable DiT's features with CFG-enhanced features obtained at low noise levels from a frozen pretrained DiT. We backpropagate the alignment loss through the trainable DiT to the VAE encoder. Experiments show that the tuned VAE improves generation quality across DiT backbone sizes, achieving performance competitive with DINO-supervised VAEs. We also observe better generation quality when using VAEs tuned with larger DiTs, supporting diffusion representations as a scalable source of supervision. A DiT trained with the tuned VAE and CFG-enhanced feature alignment achieves a gFID of $3.73$ on ImageNet $256 \times 256$ without CFG, outperforming self-contained representation alignment baselines as well as DINO-guided REPA. With CFG, it achieves a competitive gFID of $1.43$.
