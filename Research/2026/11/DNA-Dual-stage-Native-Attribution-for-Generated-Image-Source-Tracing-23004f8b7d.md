---
title: "DNA: Dual-stage Native Attribution for Generated Image Source Tracing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.13685"
tags: ["图像溯源", "生成模型归因", "DNA-30K"]
---

# DNA: Dual-stage Native Attribution for Generated Image Source Tracing

提出无需训练的DNA双阶段归因框架，端到端准确率89.11%，并构建DNA-30K基准。

[阅读原文](https://arxiv.org/abs/2607.13685)

## 内容

arXiv:2607.13685v2 Announce Type: replace
Abstract: The rapid evolution of image generation has produced numerous within-family variants, making source-model attribution of suspect images increasingly important for digital forensics. Proactive methods require watermarking or model modification, while passive methods often depend on extensive supervised training or a single reconstruction signal, limiting their ability to handle unknown sources and distinguish highly similar variants. We observe that attribution signals in latent generative models are naturally stratified across architectural levels: Variational autoencoder (VAE) cues reflect family-shared information, whereas backbone cues capture variant-specific behaviors. Motivated by this insight, we propose Dual-stage Native Attribution (DNA), a coarse-to-fine (VAE -> backbone) framework requiring no neural-network training, with supervision limited to lightweight calibration. The coarse-grained stage uses Autoencoder Double-Reconstruction (AEDR) for efficient open-set family-level screening. The fine-grained stage performs closed-set model-level attribution with Native Prediction Consistency (NPC), which compares native prediction errors of within-family variants across multiple noise levels under semantic conditioning and attributes the source via normalized calibrated scores. We construct DNA-30K--to our knowledge, the first benchmark for within-family variant attribution under open-set family-level evaluation. It comprises 30,000 images: 24 candidate models across six families spanning denoising diffusion and flow matching, plus non-candidate generated and natural images as unknown sources. Experiments show that DNA achieves 89.11% end-to-end accuracy, outperforming the strongest baseline by 33.15% even with NPC as the fine-grained stage. DNA remains stable under limited calibration samples and diverse generation configurations.
