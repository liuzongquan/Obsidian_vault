---
title: "Sphere Encoders for One-Step Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06311"
tags: ["球面编码器", "一步文生图", "自压缩损失"]
---

# Sphere Encoders for One-Step Text-to-Image Generation

将球面编码器扩展到文本到图像生成并提出自压缩损失，从零训练单次前向在GenEval达0.82，并支持删除、移动、重映射token的零样本编辑。

[阅读原文](https://arxiv.org/abs/2612.06311)

## 内容

arXiv:2612.06311v1 Announce Type: new
Abstract: One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that trains the one-step prediction to match the model's current few-step generation from the same starting point, resulting in single-pass images that match the quality of a more expensive multi-step pipeline. Trained from scratch, our model achieves 0.82 on GenEval in a single forward pass without guidance. Operating on dense visual latents, the model also performs zero-shot edits on images by deleting, moving, rescaling a subject's tokens, remapping tokens to follow a painted layout, or shifting their latents along attribute directions--each in one forward pass without inversion. Interpolating captions or latents on the sphere produces coherent intermediate images. With brief fine-tuning, the same model handles one-step inpainting, outpainting, spatial control, and instruction-based editing in a single forward pass.
