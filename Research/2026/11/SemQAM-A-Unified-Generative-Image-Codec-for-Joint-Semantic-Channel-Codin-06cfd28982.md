---
title: "SemQAM: A Unified Generative Image Codec for Joint Semantic-Channel Coding and Modulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.29643"
tags: ["SemQAM", "语义信道编码", "矢量量化"]
---

# SemQAM: A Unified Generative Image Codec for Joint Semantic-Channel Coding and Modulation

提出统一生成式图像编解码SemQAM，联合语义信道编码与调制，较分离方案节省约28%-31%码率。

[阅读原文](https://arxiv.org/abs/2610.29643)

## 内容

arXiv:2610.29643v2 Announce Type: replace
Abstract: Conventional digital image transmission typically optimizes source coding, channel coding, and modulation separately, limiting how source representations adapt to channel impairments. Such impairments can corrupt the latent representations recovered at the receiver and propagate through autoregressive coding, degrading reconstruction quality. We propose SemQAM, a unified generative image codec that supports conventional source coding and joint semantic-channel coding and modulation within a single model. SemQAM represents latent features using vector quantization (VQ), maps the resulting indices to QAM symbols, and updates the codeword selected by the detected index, encouraging easily confused symbols to represent similar latent features. We also use the conditional expectation of received codewords to approximate the receiver reconstruction at the transmitter, reducing error propagation during autoregressive coding without feedback. In the special case of noiseless transmission, SemQAM reduces to a conventional source codec called SemQAM-C. Experiments show that (i) SemQAM-C achieves lower bitrates than OneDC at matched LPIPS and DISTS, with approximately $27\times$ faster decoding. (ii) Compared with the separated SemQAM-C system using LDPC and QAM, SemQAM further achieves BD-CBR savings of 30.85%, 28.06%, and 28.80% on LPIPS, DISTS, and FID, respectively, demonstrating the benefit of joint optimization.
