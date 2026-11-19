---
title: "Rethinking the Reconstruction-Generation Gap in Representation Autoencoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31620"
tags: ["RAE", "扩散生成", "几何对齐"]
---

# Rethinking the Reconstruction-Generation Gap in Representation Autoencoders

论文指出表示自编码器重建与生成的差距源于编解码器几何失配，ImageNet-256上达0.984 gFID。

[阅读原文](https://arxiv.org/abs/2609.31620)

## 内容

arXiv:2609.31620v4 Announce Type: replace
Abstract: Fusing shallower encoder layers into a Representation Autoencoder (RAE) sharpens pixel reconstruction but degrades diffusion generation. Prior studies and the research community commonly attribute this trade-off to the latent content itself, assuming detail-rich features are harder to model. We show that this gap stems from geometric mismatch at the encoder-decoder interface. Freezing a foundation encoder preserves rich visual information, but imposes an encoder-native Euclidean metric shaped without pixel decoding, whereas the decoder amplifies sampling errors sharply along sensitive directions. At fixed information, reducing pixel error admits two dual geometric interventions: regularizing the decoder to flatten its sensitivity to latent variations, and aligning diffusion coordinates with the frozen decoder's metric at identical clean reconstruction. On ImageNet-256, aligning diffusion coordinates largely closes the guided generation penalty of multi-layer fusion and reaches state-of-the-art 0.984 gFID and 2.14 FDr6 in 80 epochs. RAEs should take information from the encoder and geometry from the decoder.
