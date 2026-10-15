---
title: "HybridStitch: Token-Adaptive Model Stitching for Efficient Diffusion Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.07815"
tags: ["HybridStitch", "扩散模型", "模型拼接"]
---

# HybridStitch: Token-Adaptive Model Stitching for Efficient Diffusion Generation

提出免训练框架HybridStitch，按token级反馈选择模型更新，图像生成提速1.63-1.68倍。

[阅读原文](https://arxiv.org/abs/2603.07815)

## 内容

arXiv:2603.07815v3 Announce Type: replace-cross
Abstract: Iterative diffusion generation requires different amounts of model capacity at different token positions. Prior model combinations allocate capacity by denoising step or by drafting and verification role. We present HybridStitch, a training-free framework that uses token-level feedback to select the model supplying each adopted update. Continuous image refinement and discrete language commitment operate on a shared generation state, while model-specific KV buffers provide attention context for selected queries. HybridStitch achieves 1.63--1.68$\times$ faster image generation and 1.15--1.58$\times$ diffusion large language model (dLLM) throughput on four main benchmarks. Estimated dLLM decode query cost decreases by 50--66% with comparable generation quality.
