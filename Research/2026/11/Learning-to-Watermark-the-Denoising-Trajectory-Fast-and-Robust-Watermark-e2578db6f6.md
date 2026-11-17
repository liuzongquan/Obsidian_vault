---
title: "Learning to Watermark the Denoising Trajectory: Fast and Robust Watermarks for Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.20304"
tags: ["DiffMark", "扩散水印", "17倍加速"]
---

# Learning to Watermark the Denoising Trajectory: Fast and Robust Watermarks for Diffusion Models

提出在去噪轨迹后段嵌入多位密钥的DiffMark水印，SD2.1/3与FLUX上抗攻击TPR近99.4%，提取比基线快约17倍。

[阅读原文](https://arxiv.org/abs/2603.20304)

## 内容

arXiv:2603.20304v3 Announce Type: replace
Abstract: Attributing diffusion-generated images to individual users requires robust recovery of per-image keys, fast verification, and unchanged generator weights. To satisfy these requirements, we present DiffMark, which learns to embed arbitrary multi-bit keys along the late denoising trajectory of a frozen generator. We embed the watermark during the final stages of image generation and reinforce it with complementary patterns to improve robustness. The watermark can then be recovered directly from the image, even after spatial transformations, without knowing the key or reversing the generation process. To reduce training memory requirements, we introduce dual-path training: a shortened generation process teaches the encoder to embed the watermark, while images from the full process teach the decoder how to recover it. Theoretically, we bound how much denoising changes a perturbation added during the final sampling steps, give a key-separation condition that we verify on the tested samplers, and identify conditions under which short-path training improves watermark decoding with the full sampler. Empirically, against 10 baselines on three datasets, we show that DiffMark balances robustness, image quality, and extraction efficiency. Across SD2.1, SD3, and FLUX on three datasets, DiffMark achieves 99.4--100% average TPR@1%FPR under distortion, removal, and adversarial attacks, with 89.4 ms extraction, approximately 17x faster than Tree-Ring and Gaussian Shading.
