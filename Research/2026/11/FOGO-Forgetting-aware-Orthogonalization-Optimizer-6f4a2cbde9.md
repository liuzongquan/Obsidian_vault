---
title: "FOGO: Forgetting-aware Orthogonalization Optimizer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10406"
tags: ["FOGO", "正交化优化器", "持续学习"]
---

# FOGO: Forgetting-aware Orthogonalization Optimizer

提出FOGO优化器，通过谱正交化与方向码本缓解梯度干扰和灾难遗忘。

[阅读原文](https://arxiv.org/abs/2606.10406)

## 内容

arXiv:2606.10406v2 Announce Type: replace-cross
Abstract: We argue that forgetting is not confined to continual learning but is a general optimization phenomenon: during standard training, dominant mini-batch gradients suppress rare but useful update directions, causing short-term forgetting at every step. When such knowledge is never revisited, these losses compound into long-term forgetting, the classical failure mode of continual learning. We introduce FOGO, a scalable optimizer that continuously detects and resolves gradient interference across both regimes. FOGO spectrally orthogonalizes momentum updates to prevent dominant directions from monopolizing optimization, then stores representative past directions in a compact codebook memory built on random projection, where pairwise distances are approximately preserved in a low-dimensional space. At each step, it resolves conflicts between the current update and the stored directions with a lightweight orthogonal correction and lifts the result back through a proximal step, with minimal overhead and without storing raw data. For replay-free task sequences, the same update stream can also be summarized by its second-order statistics, giving a full-capacity variant that outperforms a strong gradient-projection baseline at comparable memory, without storing any sample. Across class-imbalanced classification, continual visual learning under domain and class shifts, continual fine-tuning of LLaVA-7B, and GPT-2 pretraining, FOGO consistently improves convergence and knowledge retention over Adam and Muon.
