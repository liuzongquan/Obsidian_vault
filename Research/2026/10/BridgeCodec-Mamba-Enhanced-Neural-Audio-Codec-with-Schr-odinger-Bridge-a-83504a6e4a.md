---
title: "BridgeCodec: Mamba Enhanced Neural Audio Codec with Schr\\\"odinger Bridge at Low Bitrate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15453"
tags: ["BridgeCodec", "神经音频编解码", "Mamba"]
---

# BridgeCodec: Mamba Enhanced Neural Audio Codec with Schr\"odinger Bridge at Low Bitrate

BridgeCodec用薛定谔桥与Mamba U-Net在异构编解码器间转换隐表示，实现1kbps跨码率重建。

[阅读原文](https://arxiv.org/abs/2610.15453)

## 内容

arXiv:2610.15453v1 Announce Type: cross
Abstract: Neural audio codecs achieve remarkable performance but operate as closed ecosystems with rigidly co-trained encoderdecoder pairs, severely hindering interoperability. To resolve this, we propose BridgeCodec, a versatile framework that decouples these pairs by translating latent representations between mismatched, frozen endpoints. We formulate this cross-codec translation as a Schr\"odinger Bridge optimal transport problem, enabling robust mapping between disparate distributions without predefined noise priors. To efficiently capture longrange speech temporal dependencies, we integrate a Mambaenhanced U-Net architecture. We validate BridgeCodec on an extreme deployment scenario: mapping a lightweight 8 kHz source encoder directly to a 48 kHz target decoder at an ultralow bitrate of 1 kbps. Experimental results demonstrate that BridgeCodec achieves superior wideband reconstruction and high perceptual quality, successfully bridging heavily bottlenecked, heterogeneous codecs.
