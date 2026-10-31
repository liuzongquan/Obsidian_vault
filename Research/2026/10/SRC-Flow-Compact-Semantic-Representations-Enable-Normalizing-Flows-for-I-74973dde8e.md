---
title: "SRC-Flow: Compact Semantic Representations Enable Normalizing Flows for Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.18267"
tags: ["SRC-Flow", "归一化流", "语义压缩"]
---

# SRC-Flow: Compact Semantic Representations Enable Normalizing Flows for Image Generation

提出SRC-Flow先压缩RAE特征到低维语义空间再建流，ImageNet 256 gFID达1.65。

[阅读原文](https://arxiv.org/abs/2605.18267)

## 内容

arXiv:2605.18267v5 Announce Type: replace
Abstract: Normalizing flows (NFs) provide exact likelihoods and deterministic invertible sampling, but have historically lagged behind diffusion models for large-scale image generation. We identify a key obstacle: NFs are required to learn a single invertible transport over the full ambient space, making them highly sensitive to high-dimensional representations. This leads to a semantic-capacity mismatch in modern visual representation spaces, where semantic information is compact but encoded in overcomplete features. We propose SRC-Flow, which introduces a Semantic Representation Compressor (SRC) to compact high-dimensional RAE features into a low-dimensional semantic space before flow modeling and preserve reconstruction through the frozen RAE decoder. This compact space reduces the modeling burden of NFs and enables effective likelihood-based generation in semantic representation space. We further adopt constant noise regularization tailored to the fixed unconditional bijection learned by flows. On ImageNet 256x256 and 512x512, SRC-Flow achieves state-of-the-art generation quality among normalizing flow methods, with gFID scores of 1.65 and 2.07 under classifier-free guidance, while retaining exact likelihood computation in the compact semantic representation space and deterministic invertible sampling at the flow level. Codes and models will be released in the future.
