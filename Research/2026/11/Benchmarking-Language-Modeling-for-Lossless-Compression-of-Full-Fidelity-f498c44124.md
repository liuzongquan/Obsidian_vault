---
title: "Benchmarking Language Modeling for Lossless Compression of Full-Fidelity Audio"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.08683"
tags: ["Trilobyte", "无损压缩", "24位音频"]
---

# Benchmarking Language Modeling for Lossless Compression of Full-Fidelity Audio

提出字节级分词Trilobyte，首次实现可行的24位全保真音频LM无损压缩，16位及以下优于FLAC。

[阅读原文](https://arxiv.org/abs/2603.08683)

## 内容

arXiv:2603.08683v3 Announce Type: replace-cross
Abstract: Autoregressive "language" models (LMs) trained on raw waveforms can be repurposed for lossless audio compression, but prior work is limited to 8-bit audio, leaving open whether such approaches work for practical settings (16/24-bit) and can compete with existing codecs. We benchmark LM-based compression on full-fidelity audio across diverse domains (music, speech, bioacoustics), sampling rates (16kHz-48kHz), and bit depths (8, 16, 24-bit). Standard sample-level tokenization becomes intractable at higher bit depths due to vocabulary size (65K for 16-bit; 16.7M for 24-bit). We propose Trilobyte, a byte-level tokenization schema for full resolution audio, improving vocabulary scaling from $O(2^{b})$ to $O(1)$ and enabling the first tractable 24-bit LM-based lossless compression. While LMs consistently outperform FLAC and yield state-of-the-art compression at 8-bit and 16-bit, we observe that compression gains become more modest as bit depth increases beyond 8-bit.
