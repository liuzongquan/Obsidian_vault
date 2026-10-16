---
title: "InverFill: One-Step Inversion for Enhanced Few-Step Diffusion Inpainting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.23463"
tags: ["InverFill", "扩散修复", "一步反演"]
---

# InverFill: One-Step Inversion for Enhanced Few-Step Diffusion Inpainting

提出InverFill一步反演，将掩码图像语义注入初始噪声，提升少步扩散修复保真度和文本一致性。

[阅读原文](https://arxiv.org/abs/2603.23463)

## 内容

arXiv:2603.23463v3 Announce Type: replace-cross
Abstract: Recent diffusion-based models achieve photorealism in image inpainting but require many sampling steps, limiting practical use. Few-step text-to-image models offer faster generation, but naively applying them to inpainting yields poor harmonization and artifacts between the background and inpainted region. We trace this cause to random Gaussian noise initialization, which under low function evaluations causes semantic misalignment and reduced fidelity. To overcome this, we propose InverFill, a one-step inversion method tailored for inpainting that injects semantic information from the input masked image into the initial noise, enabling high-fidelity few-step inpainting. Instead of training inpainting models, InverFill leverages few-step text-to-image models in a blended sampling pipeline with semantically aligned noise as input, significantly improving vanilla blended sampling and even matching specialized inpainting models at low NFEs. Moreover, InverFill does not require real-image supervision and only adds minimal inference overhead. Extensive experiments show that InverFill consistently boosts baseline few-step models, improving image quality and text coherence without costly retraining or heavy iterative optimization.
