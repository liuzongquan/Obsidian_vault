---
title: "Confidence-Based Decoding is Provably Efficient for Diffusion Language Models under Random Ordering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.22248"
tags: ["置信度解码", "扩散语言模型", "理论保证"]
---

# Confidence-Based Decoding is Provably Efficient for Diffusion Language Models under Random Ordering

为扩散语言模型置信度解码建立理论框架，证明熵和策略可在低熵分布下显著加速采样。

[阅读原文](https://arxiv.org/abs/2603.22248)

## 内容

arXiv:2603.22248v2 Announce Type: replace-cross
Abstract: Diffusion language models (DLMs) have emerged as a promising alternative to autoregressive (AR) models for language modeling, allowing flexible generation order and parallel generation of multiple tokens. However, this flexibility introduces a challenge absent in AR models: the \emph{decoding strategy}---which determines the order and number of tokens generated at each iteration---critically affects sampling efficiency. Among decoding strategies explored in practice, confidence-based methods, which adaptively select which and how many tokens to unmask based on prediction confidence, have shown strong empirical performance. Despite this success, our theoretical understanding of confidence-based decoding remains limited. In this work, we develop the first theoretical analysis framework for confidence-based decoding in DLMs. We focus on an entropy sum-based strategy that continues unmasking tokens in a uniformly random order within each iteration until the cumulative entropy exceeds a threshold, and show that it achieves $\varepsilon$-accurate sampling in KL divergence with an expected number of iterations $\widetilde O(H(X\_0)/\varepsilon)$, where $H(X\_0)$ denotes the entropy of the target data distribution and $\widetilde O(\cdot)$ denotes an asymptotic upper bound up to constant and logarithmic factors. Notably, this strategy yields substantial sampling acceleration when the data distribution has low entropy relative to the sequence length, while automatically adapting to the intrinsic complexity of data without requiring prior knowledge or hyperparameter tuning. Overall, our results provide a theoretical foundation for confidence-based decoding and may inform the design of more efficient decoding strategies for DLMs.
