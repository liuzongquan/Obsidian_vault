---
title: "GenRA: Ultra-Low-Bitrate Generative Video Compression via Representation Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08099"
tags: ["GenRA", "生成式视频压缩", "超低码率"]
---

# GenRA: Ultra-Low-Bitrate Generative Video Compression via Representation Adaptation

将预训练视频VAE向量量化为离散token并联合优化熵模型，码率大幅下降。

[阅读原文](https://arxiv.org/abs/2611.08099)

## 内容

arXiv:2611.08099v2 Announce Type: replace
Abstract: Preserving fine visual details in ultra-low-bitrate video compression remains challenging due to the loss of critical information. Recent generative video compression methods exploit generative priors to improve perceptual quality. These pretrained generative representations are generally not optimized for compression. Some approaches therefore use an additional learned codec to map them into a separate latent space for compression. To this end, we propose GenRA, which adapts pretrained video representations for direct quantization and entropy coding without an additional learned codec. Specifically, we use vector quantization to adapt a pretrained video VAE into a discrete video tokenizer. A lightweight categorical autoregressive entropy model combines local and global context to model the probabilities of the resulting token indices. We jointly optimize the tokenizer and entropy model using a differentiable rate surrogate, allowing the encoder to adjust token assignments based on coding cost and reconstruction quality. Experiments on UVG, MCL-JCV, and HEVC Class B show average bitrate savings of 84.1% and 82.3% over GLC-Video in terms of LPIPS and DISTS, respectively.
