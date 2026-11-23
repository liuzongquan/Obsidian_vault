---
title: "RefDecoder: Enhancing Visual Generation with Conditional Video Decoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.15196"
tags: ["RefDecoder", "视频VAE", "参考注意力"]
---

# RefDecoder: Enhancing Visual Generation with Conditional Video Decoding

提出参考条件视频VAE解码器RefDecoder，将参考图像token注入各上采样阶段，重建PSNR最高提升2.1dB且可即插即用。

[阅读原文](https://arxiv.org/abs/2605.15196)

## 内容

arXiv:2605.15196v2 Announce Type: replace
Abstract: Video generation powers a vast array of downstream applications. However, while the de facto standard, i.e., latent diffusion models, typically employ heavily conditioned denoising networks, their decoders often remain unconditional. We observe that this architectural asymmetry leads to significant loss of detail and inconsistency relative to the input image. To address this, we argue that the decoder requires equal conditioning to preserve structural integrity. We introduce RefDecoder, a reference-conditioned video VAE decoder by injecting high-fidelity reference image signal directly into the decoding process via reference attention. Specifically, a lightweight image encoder maps the reference frame into the detail-rich high-dimensional tokens, which are co-processed with the denoised video latent tokens at each decoder up-sampling stage. We demonstrate consistent improvements across several distinct decoder backbones (e.g., Wan 2.1 and VideoVAE+), achieving up to +2.1 dB PSNR over the unconditional baselines on the Inter4K, WebVid, and Large Motion reconstruction benchmarks. Notably, RefDecoder can be directly swapped into existing video generation systems without additional fine-tuning, and we report across-the-board improvements in subject consistency, background consistency, and overall quality scores on the VBench I2V benchmark. Beyond I2V, RefDecoder generalizes well to a wide range of visual generation tasks such as style transfer and video editing refinement.
