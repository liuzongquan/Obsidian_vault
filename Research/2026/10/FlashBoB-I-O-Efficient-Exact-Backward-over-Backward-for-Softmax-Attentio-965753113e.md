---
title: "FlashBoB: I/O-Efficient Exact Backward-over-Backward for Softmax Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.24089"
tags: ["FlashBoB", "attention二阶导", "长上下文"]
---

# FlashBoB: I/O-Efficient Exact Backward-over-Backward for Softmax Attention

提出无N×N中间张量的精确attention二阶反向算法，单卡A100支持262K序列，较FlashBack快至6.3倍。

[阅读原文](https://arxiv.org/abs/2609.24089)

## 内容

arXiv:2609.24089v2 Announce Type: replace-cross
Abstract: Transformer models built on the attention mechanism have become a central building block in modern deep learning, yet softmax attention remains a major bottleneck for long-context workloads. While FlashAttention makes the forward and first backward passes I/O-efficient, it does not support backward-over-backward (BoB), which enables exact differentiation through the backward pass for applications such as second-order optimization, test-time training, gradient-based memory, and meta-learning. Existing BoB implementations either materialize large intermediate tensors or exhaust GPU memory at long sequence lengths. We present FlashBoB, an exact, I/O-efficient algorithm for BoB in softmax attention that keeps computation within on-chip tiles and avoids all $N \times N$ intermediate tensors, where $N$ is the sequence length. The key insight is a hierarchical affine structure in the softmax double backward: two row-wise scalars determine all outputs through affine transformations. This yields a two-pass schedule with bounded on-chip static random-access memory (SRAM) usage and minimal off-chip high-bandwidth memory (HBM) traffic. FlashBoB achieves $\Theta(N^2 d^2/M)$ HBM traffic ($d$ is the head dimension and $M$ is the memory size) and, within the standard FlashAttention-style score-recomputation model, matches the inherited large-cache lower bound for exact forward attention. Empirically, it scales exact attention BoB to $N=262\text{K}$ on a single A100 80GB GPU, where prior PyTorch exact baselines fail by $N=16\text{K}$, and is up to $6.3\times$ faster than FlashBack. These results make exact second-order attention practical at long-context sequence lengths where prior implementations cannot run efficiently.
