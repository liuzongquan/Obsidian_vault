---
title: "Joint Semantic-Channel Coding and Modulation for Generative Image Transmission"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29643"
tags: ["SemQAM", "语义信道编码", "生成图像传输"]
---

# Joint Semantic-Channel Coding and Modulation for Generative Image Transmission

提出语义-信道联合编码调制SemQAM，用VQ索引映射QAM符号，同等LPIPS下信道使用减少18.57%。

[阅读原文](https://arxiv.org/abs/2610.29643)

## 内容

arXiv:2610.29643v1 Announce Type: new
Abstract: Digital image transmission typically optimizes source coding, channel coding, and modulation separately, limiting how source representations adapt to channel impairments. We propose SemQAM, a joint semantic-channel coding and modulation scheme for generative image transmission converting source to modulated symbols, such as standard QAM symbols. Channel impairments create two challenges: they can corrupt the latent representation at the receiver, and this corruption can compound through autoregressive coding, degrading reconstruction quality. First, SemQAM represents latent features with vector quantization (VQ), maps each VQ index to a QAM symbol, and updates the codeword corresponding to the detected symbol so that channel impairments directly affect codebook learning. Moreover, SemQAM uses the conditional expectation of received codewords to approximate the receiver reconstruction and reduce error propagation during autoregressive coding. SemQAM supports multiple SNRs and CBRs in a unified model, while also supporting conventional source coding through SemQAM-C. Experiments show that (i) under the same LDPC and QAM settings, SemQAM-C outperforms OneDC in LPIPS and DISTS with substantially lower complexity, showing that the unified model retains competitive capability for source coding. (ii) Compared with this separated counterpart, SemQAM reduces channel uses by 18.57% at matched LPIPS and outperforms the compared JSCC methods, demonstrating the benefit of joint coding.
