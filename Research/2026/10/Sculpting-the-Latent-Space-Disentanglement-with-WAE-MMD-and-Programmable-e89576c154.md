---
title: "Sculpting the Latent Space: Disentanglement with WAE-MMD and Programmable Priors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.11953"
tags: ["WAE-MMD", "解耦表示", "可编程先验"]
---

# Sculpting the Latent Space: Disentanglement with WAE-MMD and Programmable Priors

用MMD直接塑造聚合后验实现可编程先验，检测到的纠缠较领先基线降低70%。

[阅读原文](https://arxiv.org/abs/2510.11953)

## 内容

arXiv:2510.11953v2 Announce Type: replace-cross
Abstract: Learning disentangled representations, where semantic features are independently captured in a latent space, is dominated by Variational Auto Encoders (VAE) and Adversarial Training. In this paper, we provide direct quantitative and visual evidence that these methods consistently fail to enforce the target factorized representation on the aggregate posterior, leading to entangled representations. We quantify this failure using the Latent Predictability Score (LPS), an unsupervised metric of mutual predictability that empirically lower bounds the level of entanglement in a latent space. To address these limitations, we leverage the non-parametric Maximum Mean Discrepancy (MMD) to directly sculpt the aggregate posterior enabling programmable priors. We demonstrate (1) state-of-the-art unsupervised statistical independence, with a 70% reduction in detected entanglement compared to leading baselines; (2) the flexibility to optionally inject semi-supervised information for explicit semantic alignment; and (3) precise shaping of the aggregate posterior distribution (validated through quantization-aware training) without sacrificing reconstruction quality.
