---
title: "ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01466"
tags: ["ScaleSR", "4K超分", "像素扩散"]
---

# ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion

提出ScaleSR一步像素扩散Transformer，将受限尺度注意力与自适应Euler步结合，免分块重建整张4K图像并比一步VOSR快3.8倍。

[阅读原文](https://arxiv.org/abs/2612.01466)

## 内容

arXiv:2612.01466v1 Announce Type: new
Abstract: Pretrained diffusion priors drive most recent progress in real-world image super-resolution (Real-ISR). However, pretrained backbones operate at a limited native resolution, and direct 4K training suffers from prohibitive computational cost and data scarcity. Consequently, Real-ISR models are fine-tuned only on small patches, leaving a train-test scale mismatch when restoring a whole 4K image. Most existing methods work around this mismatch with tiled inference, which processes each tile at the training scale. The price is that the model runs separately on every tile without cross-region interaction and repeats computation in overlapping areas. In this paper, we propose ScaleSR, a one-step pixel diffusion transformer that resolves this scale mismatch inside the network to restore whole 4K images without tiling. Specifically, Scale Localized Restoration confines self-attention to sliding windows at the training scale and derives the resolution-dependent noise-scale condition from the window rather than the full image. To further improve restoration quality on whole 4K images, Inter View Prediction Matching trains on pairs of overlapping views and encourages their predictions to agree in the shared region. At the output stage, Variable Euler Step replaces the full Euler step of one-step x-prediction with an adaptive step size across frequency bands and spatial positions. Extensive experiments show that ScaleSR, fine-tuned only on 512x512 patches, achieves leading perceptual quality from 512x512 to 4K and restores a 4096x4096 image 3.8x faster than one-step VOSR. Beyond 4K, a single GPU suffices to restore a whole 10240x10240 image in one forward pass. The project page is available at https://w-jg.github.io/ScaleSR/.
