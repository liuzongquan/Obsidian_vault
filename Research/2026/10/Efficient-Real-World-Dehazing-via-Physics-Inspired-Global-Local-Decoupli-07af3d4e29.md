---
title: "Efficient Real-World Dehazing via Physics-Inspired Global-Local Decoupling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.25732"
tags: ["PGL-Net", "图像去雾", "轻量化"]
---

# Efficient Real-World Dehazing via Physics-Inspired Global-Local Decoupling

物理启发的全局-局部解耦去雾网络，PSNR最高提升2.6dB，推理延迟降低10倍以上。

[阅读原文](https://arxiv.org/abs/2606.25732)

## 内容

arXiv:2606.25732v2 Announce Type: replace
Abstract: Real-world single image dehazing is highly ill-posed due to spatially and spectrally varying scattering, while practical deployment demands lightweight and low-latency models. Existing approaches either rely on fragile physical inversion under simplified assumptions or adopt heavy blind architectures unsuitable for edge deployment. To overcome these limitations, we propose PGL-Net (Physics-Inspired Global-Local Decoupling Network), a lightweight framework that incorporates physical inductive biases via operator-level emulation, avoiding explicit parameter estimation. It decouples dehazing into global distribution rectification and local structural refinement. A Physics-Inspired Affine Fusion (PAF) module performs globally conditioned alignment across hierarchical skip connections to compensate for haze-induced bias, while a compact Degradation-Aware Modulation (DAM) block adaptively restores spatially and spectrally variant details through dynamic feature modulation. Extensive experiments on multiple real-world benchmarks demonstrate that PGL-Net achieves state-of-the-art restoration quality with significantly reduced complexity. Compared with the recent SOTA SGDN, the Tiny variant (PGL-Net-T) improves PSNR by up to 2.6dB and consistently enhances downstream object detection accuracy, while achieving over a 10x reduction in inference latency. Code is available at https://github.com/sc-30-bit/PGL-Net}{github.com/sc-30-bit/PGL-Net.
