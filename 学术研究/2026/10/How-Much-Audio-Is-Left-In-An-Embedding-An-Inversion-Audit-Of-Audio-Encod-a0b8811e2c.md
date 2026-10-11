---
title: "How Much Audio Is Left In An Embedding? An Inversion Audit Of Audio Encoders"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12250"
tags: ["音频编码器", "嵌入反转", "信息保留"]
---

# How Much Audio Is Left In An Embedding? An Inversion Audit Of Audio Encoders

通过源重建审计音频编码器嵌入，比较VGGish、CLAP、EnCodec等保留的音频信息。

[阅读原文](https://arxiv.org/abs/2610.12250)

## 内容

arXiv:2610.12250v1 Announce Type: cross
Abstract: Pretrained audio encoders are reused for downstream tasks that are often unknown when the encoder is trained, so their usefulness depends partly on which signal properties survive the pretext objective. We study this retained information through paired source reconstruction. Using a shared Stable Audio Open latent diffusion decoder, we reconstruct five-second, 44.1-kHz stereo music from frozen representations produced by supervised classifiers (VGGish, ConvNeXt), an audio-text contrastive model (CLAP), and a waveform-reconstruction model (EnCodec). These objectives impose different pressures to preserve source detail, while their exposed interfaces vary substantially in temporal and spectral resolution. Evaluating on the Million Song Dataset (MSD), we find clear differences in reconstructability across encoder families, while within encoder comparisons show improved recovery when finer temporal or spectral structure is exposed. Even compressed task oriented embeddings support reconstructions that preserve measurable source specificity and high level musical content.
