---
title: "SpiderMark: Hybrid Watermarking for Generative AI via Algorithmic Injection and Learning-Based Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24200"
tags: ["SpiderMark", "扩散水印", "ResNet验证器"]
---

# SpiderMark: Hybrid Watermarking for Generative AI via Algorithmic Injection and Learning-Based Verification

提出SpiderMark，在初始潜噪声傅里叶域注入蛛网图案并用ResNet-18验证器输出置信度，九种条件下八种准确率最高。

[阅读原文](https://arxiv.org/abs/2611.24200)

## 内容

arXiv:2611.24200v1 Announce Type: cross
Abstract: The proliferation of diffusion-based generative models has intensified the need for reliable methods to trace and verify the provenance of AI-generated images. Existing watermarking approaches for diffusion models typically rely on isotropic frequency patterns and handcrafted detection metrics, which are prone to directional vulnerability and threshold instability across diverse image transformations. We propose SpiderMark, a hybrid watermarking framework that combines algorithmic frequency-domain injection with learning-based probabilistic verification, requiring no modifications to pretrained diffusion model weights. SpiderMark embeds a structured spider-web pattern, comprising radial spokes and concentric polygonal rings, into the Fourier representation of the initial latent noise, and trains a lightweight ResNet-18 verifier augmented with auxiliary similarity cues (PSNR and L1) to produce a continuous watermark confidence score for watermark detection. Across nine evaluation conditions, SpiderMark achieves the highest fixed-threshold Accuracy in eight, while retaining strong detection on unseen COCO prompts without verifier retraining. CLIP similarity and FID measurements show that these detection gains are accompanied by small measured differences in prompt alignment and distributional image quality. SpiderMark establishes that structured watermark geometry and learned probabilistic verification can be unified into a single, practical framework, bridging the gap between imperceptibility, robustness, and real-world verifiability for generative AI content attribution.
