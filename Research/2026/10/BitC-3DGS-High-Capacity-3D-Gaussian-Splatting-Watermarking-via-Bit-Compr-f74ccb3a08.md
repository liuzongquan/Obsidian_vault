---
title: "BitC-3DGS: High-Capacity 3D Gaussian Splatting Watermarking via Bit Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29583"
tags: ["BitC-3DGS", "3DGS水印", "比特压缩"]
---

# BitC-3DGS: High-Capacity 3D Gaussian Splatting Watermarking via Bit Compression

提出BitC-3DGS比特压缩水印，每令牌编码多位信息，支持128比特消息且保持渲染保真。

[阅读原文](https://arxiv.org/abs/2605.29583)

## 内容

arXiv:2605.29583v2 Announce Type: replace
Abstract: High-capacity watermarking is necessary for 3D Gaussian Splatting (3DGS) assets to embed rich information (\eg, ownership, provenance, and authentication codes), enabling reliable identification and provenance tracking in large-scale 3D asset pipelines. Existing bit-to-token watermarking methods based on a pre-trained text encoder are limited to 77-bit messages due to CLIP's fixed 77-token context length, as tokens beyond this limit are unsupported by learned positional embeddings. To address this limitation, we introduce BitC-3DGS, a bit-compression framework that encodes multiple message bits per token. It employs a bit-compressed tokenization scheme that encodes multiple bits within the same chunk into a single semantic token. To enable recovery of the compressed information, it further introduces a dual-branch architecture for joint chunk decompression and bit decoding, along with a hard-message sampling strategy to improve combinatorial coverage during decoder training. Extensive experiments on the Blender and LLFF datasets demonstrate the effectiveness of BitC-3DGS for high-capacity watermarking, achieving high message recovery accuracy and rendering fidelity. For example, it supports 128-bit message capacity with recovery accuracy comparable to that of 64-bit messages in recent state-of-the-art methods.
