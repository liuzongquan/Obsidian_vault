---
title: "ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06314"
tags: ["ScaleTok", "视觉token预算", "扩散Transformer"]
---

# ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?

提出连续视觉tokenizer ScaleTok与CAPE位置嵌入，解耦序列长度与patch网格，实验表明视觉预算可按图像面积平方根增长且保持重建与生成质量。

[阅读原文](https://arxiv.org/abs/2612.06314)

## 内容

arXiv:2612.06314v1 Announce Type: new
Abstract: Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each aspect ratio before interpolation, enabling us to compare fixed, square-root, and linear allocation while training a single tokenizer per configuration jointly across four ImageNet-1K geometries. To distinguish the capacity available inside the tokenizer from the visual budget passed to the generator, we vary the number of padded text positions while holding the class name and visual budget fixed. With a ViT-B/16 backbone, these additional positions improve reconstruction FID under fixed and square-root allocation at larger image sizes but worsen it under linear allocation, suggesting a register-like role when the visual budget is constrained. We show that the visual budget can grow with the square root of image area while retaining both reconstruction fidelity and generation quality. At 512x512 with 256 text-token positions, square-root allocation approaches linear reconstruction fidelity with half as many visual tokens and yields comparable generation FID at roughly half the estimated DiT-XL cost per denoising step.
