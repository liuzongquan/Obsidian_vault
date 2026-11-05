---
title: "D3D: Decoupled Diffusion Drafting for Asynchronous Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06425"
tags: ["D3D", "扩散草稿", "异步投机解码"]
---

# D3D: Decoupled Diffusion Drafting for Asynchronous Speculative Decoding

论文提出独立扩散草稿器D3D，异步投机解码在Qwen3-8B/32B上平均加速5倍以上。

[阅读原文](https://arxiv.org/abs/2611.06425)

## 内容

arXiv:2611.06425v1 Announce Type: new
Abstract: Target-conditioned diffusion drafters predict candidate tokens in parallel, yet each new block must wait for updated target-model hidden states. This forces drafting and verification to run sequentially, limiting speedup even though each block is generated in one pass. We introduce D3D, a standalone diffusion drafter that removes this inter-round dependency. D3D combines blockwise denoising with auxiliary autoregressive supervision to achieve long accepted prefixes without target hidden states. This independence lets D3D draft successor blocks during verification in one packed pass, enabling asynchronous speculative decoding. We progressively prune layers according to their effect on acceptance length to reduce the cost of packed drafting. Removing five of 36 layers retains over 99\% of mean acceptance length across three benchmarks with Qwen3-8B as the target. Across seven benchmarks, D3D averages 5.00$\times$ and 5.71$\times$ decoding speedup with Qwen3-8B and Qwen3-32B targets, compared with 4.03$\times$ and 3.67$\times$ for DFlash. On GSM8K with Qwen3-32B, speedup reaches 7.48$\times$. Code is publicly available at https://github.com/fudan-generative-vision/D3D.
