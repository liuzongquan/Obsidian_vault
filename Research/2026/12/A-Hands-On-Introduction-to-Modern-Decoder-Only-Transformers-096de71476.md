---
title: "A Hands-On Introduction to Modern Decoder-Only Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01682"
tags: ["Transformer教程", "RoPE", "PyTorch"]
---

# A Hands-On Introduction to Modern Decoder-Only Transformers

逐步讲解现代解码器Transformer，从分词、注意力到训练生成，附单文件PyTorch实现。

[阅读原文](https://arxiv.org/abs/2612.01682)

## 内容

arXiv:2612.01682v1 Announce Type: new
Abstract: We follow one message through a modern decoder-only Transformer, from byte-level subword tokenization to autoregressive generation and next-token training. Equations and tensor shapes connect learned embeddings, causal self-attention with pre-normalization and rotary position embeddings (RoPE), SwiGLU feed-forward networks, and a tied vocabulary head to a single-file PyTorch implementation. The 370,848-parameter model can be trained on a CPU. Tests check individual operations, and a small synthetic corpus exercises the full training-to-generation path. We compare the miniature model with documented architectures and explain how caching, batching, and attention kernels affect computation and memory.
