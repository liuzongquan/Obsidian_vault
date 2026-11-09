---
title: "DUET: Dual-Sparse Inference for Block Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09239"
tags: ["DUET", "扩散语言模型", "KV稀疏"]
---

# DUET: Dual-Sparse Inference for Block Diffusion Language Models

DUET提出免训练双稀疏推理框架，对block扩散语言模型做前缀KV与查询稀疏，32K上下文端到端提速最高2.41倍。

[阅读原文](https://arxiv.org/abs/2611.09239)

## 内容

arXiv:2611.09239v1 Announce Type: new
Abstract: Diffusion language models (DLMs) enable parallel token generation through iterative denoising, yet their inference remains costly due to repeated attention over a growing historical prefix and repeated processing of the entire current generation block. Historical attention becomes increasingly expensive as generation progresses, while all current-block positions are propagated through the Transformer at every denoising step even though only a small fraction are typically resolved at that step. In this paper, we introduce Duet, a training-free dual-sparse inference framework that addresses these challenges through prefix Key-Value (KV) sparsity and early query sparsity, respectively. Specifically, Duet exploits the concentration and cross-step stability of historical attention within each generation block to construct a compact historical KV subset that is reused across denoising steps. For query sparsity, Duet predicts update positions from shallow representations and propagates only the corresponding queries through the suffix Transformer layers, avoiding deep computation at positions unlikely to be updated in the current step. Experiments show that Duet maintains competitive accuracy while achieving 1.34$\times$/2.83$\times$ end-to-end/per-step speedups on LLaDA2.1-mini and 2.41$\times$/4.72$\times$ on SDAR-8B-Chat-b32 at a 32K context length.
