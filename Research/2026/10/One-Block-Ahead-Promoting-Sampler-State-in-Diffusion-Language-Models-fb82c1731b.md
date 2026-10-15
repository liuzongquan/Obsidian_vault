---
title: "One Block Ahead: Promoting Sampler State in Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19510"
tags: ["One Block Ahead", "扩散语言模型", "并发解码"]
---

# One Block Ahead: Promoting Sampler State in Diffusion Language Models

提出免训练解码算法One Block Ahead，与当前块并行去噪下一块并同步推进采样器状态，在DiffusionGemma上每次前向生成token数提升42.3%，吞吐提升16.3%。

[阅读原文](https://arxiv.org/abs/2610.19510)

## 内容

arXiv:2610.19510v1 Announce Type: new
Abstract: Block-diffusion language models denoise a whole block of token positions in parallel so each forward pass can emit many tokens. However, blocks are still denoised in strict sequence, a cost that within-block acceleration leaves untouched. Here, we investigate decoding blocks concurrently and propose One Block Ahead (OBA), a training-free decoding algorithm that denoises the next block alongside the current one. We demonstrate that for uniform-state diffusion LMs, where a block's denoising progress is not visible in its intermediate tokens, concurrent decoding is advantageous if the next block's tokens are promoted together with the corresponding sampler state, including the self-conditioning signal and the denoising time. We also derive a break-even criterion that relates the benefit of OBA to the relative cost of a paired-block forward pass. On DiffusionGemma, a state-of-the-art diffusion LM, OBA increases the tokens per forward pass by 42.3% (from 15.64 to 22.25) and the single-request denoising throughput by 16.3%, averaged over ten benchmarks, with a small accuracy regression.
