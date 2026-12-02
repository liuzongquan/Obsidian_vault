---
title: "VoRTeC: Taming Foundation Flow for One-step Real time Video Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02291"
tags: ["VoRTeC", "视频压缩", "一步解码"]
---

# VoRTeC: Taming Foundation Flow for One-step Real time Video Compression

提出基于Wan2.1流模型的视频压缩框架VoRTeC，无需访问流匹配网络梯度即实现一步解码，比特消耗比扩散方法降58%。

[阅读原文](https://arxiv.org/abs/2609.02291)

## 内容

arXiv:2609.02291v3 Announce Type: replace-cross
Abstract: Ultra-low bitrate video compression still faces critical challenges: traditional neural video compression inevitably introduces blurring artifacts, while diffusion-based generative video compression suffers from excessive decoding latency and poor temporal consistency. To address these issues, we propose $\mathtt{VoRTeC}$, a Video Compression framework built upon a foundational flow model (Wan2.1). By compactly encoding latent video representations, predicting the positions of compressed representations along flow trajectories, and integrating multi-scale priors, $\mathtt{VoRTeC}$ enables the compressor to harness generative video flow priors effectively. Without accessing the parameters or gradients of flow matching networks, our framework achieves one-step decoding and reconstructions with high perceptual fidelity. Meanwhile, we maintain consistency across frame groups via tail-frame reuse and prior caching. Extensive experiments demonstrate that our method reduces bit consumption by 58\% compared to prior diffusion-based approaches, with decoding speed boosted by 3 to 197 times: $\mathtt{VoRTeC}$ achieves a decoding speed of 13 FPS at 720p and 32 FPS at 480p.
