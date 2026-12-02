---
title: "Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01206"
tags: ["Video-PiD", "像素扩散", "视频世界模型"]
---

# Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models

提出流式像素空间扩散渲染器Video-PiD，单次前向统一解码、上采样与细节合成，在2560x1440下较原生VAE解码提速约2倍。

[阅读原文](https://arxiv.org/abs/2612.01206)

## 内容

arXiv:2612.01206v1 Announce Type: new
Abstract: Interactive video world models require high-fidelity, temporally coherent visual feedback under tight latency constraints, yet low-resolution latents and accelerated sampling degrade visual quality. Standard backends decode latents with a native VAE before applying separate video refinement, incurring sequential overhead. We present Video-PiD, a streaming pixel-space diffusion renderer that directly maps generative latents to high-resolution, temporally coherent video in one forward pass per chunk, unifying decoding, upsampling, and detail synthesis. A visual transformer organizes spatiotemporal context while a parallel causal pixel branch synthesizes fine detail, using block-causal attention and bounded state for continuous output. Lightweight conditioning interfaces allow this shared renderer to support diverse upstream generators with different latent representations. To build this rendering prior from scratch without pretrained video backbones, we use a perturbation-conditioned progressive curriculum across spatial, temporal, and multi-resolution stages. We then adapt this prior to generated output distributions using generated inputs paired with enhanced pseudo-HQ targets, mitigating synthesis blur, visual hallucinations, and autoregressive flicker. Finally, spatial and temporal adversarial post-training enables one-step rendering with fine visual detail and temporal coherence. At 2560 x 1440 on GenRender-300, Video-PiD improves all four perceptual quality metrics across five video generators while achieving a 2.06-2.09x speedup and reducing peak GPU memory by 8.1-11.2% over native VAE decoding followed by FlashVSR Plus Turbo.
