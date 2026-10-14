---
title: "CodecFlow: Efficient Bandwidth Extension via Conditional Flow Matching in Neural Codec Latent Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.02022"
tags: ["CodecFlow", "语音带宽扩展", "流匹配"]
---

# CodecFlow: Efficient Bandwidth Extension via Conditional Flow Matching in Neural Codec Latent Space

提出CodecFlow，在神经编解码器连续隐空间用条件流匹配和结构约束RVQ做语音带宽扩展，在8k到16k/44.1k任务提升频谱与感知质量。

[阅读原文](https://arxiv.org/abs/2603.02022)

## 内容

arXiv:2603.02022v3 Announce Type: replace-cross
Abstract: Speech Bandwidth Extension improves clarity and intelligibility by restoring/inferring appropriate high-frequency content for low-bandwidth speech. Existing methods often rely on spectrogram or waveform modeling, which can incur higher computational cost and have limited high-frequency fidelity. Neural audio codecs offer compact latent representations that better preserve acoustic detail, yet accurately recovering high-resolution latent information remains challenging due to representation mismatch. We present CodecFlow, a neural codec-based BWE framework that performs efficient speech reconstruction in a compact latent space. CodecFlow employs a voicing-aware conditional flow converter on continuous codec embeddings and a structure-constrained residual vector quantizer to improve latent alignment stability. Optimized end-to-end, CodecFlow achieves strong spectral fidelity and enhanced perceptual quality on 8 kHz to 16 kHz and 44.1 kHz speech BWE tasks.
