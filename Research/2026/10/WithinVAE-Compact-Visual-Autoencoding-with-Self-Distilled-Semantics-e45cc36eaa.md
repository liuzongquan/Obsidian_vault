---
title: "WithinVAE: Compact Visual Autoencoding with Self-Distilled Semantics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36593"
tags: ["WithinVAE", "视觉自编码", "自蒸馏"]
---

# WithinVAE: Compact Visual Autoencoding with Self-Distilled Semantics

提出WithinVAE在自编码器内部用自蒸馏学习语义，4倍压缩下重建指标优于RPiAE。

[阅读原文](https://arxiv.org/abs/2610.36593)

## 内容

arXiv:2610.36593v1 Announce Type: new
Abstract: Visual autoencoders must balance reconstruction fidelity, compactness, and semantic structure. Existing semantic tokenizers typically inherit semantics from pretrained recognition encoders, whose invariances can discard the appearance detail required for inversion. We show that this inheritance is unnecessary: semantic structure can be learned inside an autoencoder's own reconstructive representation. We introduce WithinVAE, a compact variational visual autoencoder with a sequential bottleneck, DINO/iBOT-style self-distillation from an exponential-moving-average copy of the autoencoder itself, and position-dependent token masking to achieve a 4-fold compression ratio, which is free of pretrained representation encoder or external semantic target. On ImageNet-1K at $256\times256$, WithinVAE improves all four reported reconstruction metrics over RPiAE including PSNR by 1.36 dB, while using half its latent scalar capacity. Under frozen evaluation, the same latents improve linear probing by 6.5 points over RPiAE and 5.1 points over our reconstruction-only baseline, attributing the semantic gains to self-distillation rather than architecture or external supervision. An auxiliary latent-to-latent model reproduces the ordered-compression trend, and a pixel-to-latent model transfers the objective to a pretrained generative space. These results separate the origin of semantic supervision from its use: a compact visual autoencoder can organize semantic structure without borrowing a recognition representation.
