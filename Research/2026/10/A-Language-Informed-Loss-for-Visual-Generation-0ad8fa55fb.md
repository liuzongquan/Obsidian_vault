---
title: "A Language-Informed Loss for Visual Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23653"
tags: ["LILIE", "语言信息损失", "可逆编码"]
---

# A Language-Informed Loss for Visual Generation

提出可逆语言信息编码器LILIE，用与VLM联合训练的正则化流为文生图提供语言监督损失，gFD降低14点。

[阅读原文](https://arxiv.org/abs/2610.23653)

## 内容

arXiv:2610.23653v1 Announce Type: new
Abstract: End-to-end visual generation with pixel-space loss has recently achieved competitive performance without the need for learned image tokenizers. In this work, we study whether language-informed supervision can provide a richer training signal than pixel loss for visual generation. We introduce LILIE (pronounced "lily"), a Language-Informed and Lossless Image Encoder. LILIE is an invertible image transform trained such that a vision-language model can recover captions from noised features. The encoder uses a normalizing flow transformer trained jointly with a vision-language model via next token prediction. We then use the encoder to extract a simple language-informed loss for text-to-image generation. We train JiT models with LILIE loss, reducing gFD by 14 points (66.84 $\to$ 53.01) against a pixel-only baseline on the GPIC dataset. Our code, encoders, and generative models are available at https://suchiragarwal.com/lilie.
