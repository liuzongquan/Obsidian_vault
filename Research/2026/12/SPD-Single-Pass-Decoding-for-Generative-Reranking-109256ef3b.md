---
title: "SPD: Single Pass Decoding for Generative Reranking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.01807"
tags: ["SPD", "单次解码", "生成式重排"]
---

# SPD: Single Pass Decoding for Generative Reranking

提出单次前向解码全部序号的SPD重排解码策略，0.6B学生模型质量接近32B教师且延迟低44-88倍，端到端28毫秒。

[阅读原文](https://arxiv.org/abs/2609.01807)

## 内容

arXiv:2609.01807v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) achieve state-of-the-art generative ranking quality, but the ranking they produce must be decoded, and autoregressive decoding spends one sequential forward pass per emitted token. We observe that the only tokens a ranker must emit are the $N$ ordinal values, corresponding to the number of positions available to rank, naming the items in ranked order, and that this narrow, permutation-structured output format admits decoding strategies which are much more efficient than left-to-right generation. We introduce SPD (Single Pass Decoding), a format-specialized decoding strategy that decodes all $N$ ordinals in $O(1)$ forward passes. SPD reads an $N \times K$ item-position score matrix off the LLM's prefill hidden states with a lightweight self-attention head, then decodes the ordinals as the optimal bipartite assignment of that matrix via the Hungarian algorithm, yielding a valid permutation by construction rather than by repair, without enumerating candidate prefixes or re-querying the LLM. Through a systematic study of training signals and backbone adaptation, we show that LoRA-based fine-tuning combined with autoregressive LLM ranking distillation reaches 28 ms end-to-end inference, $3.1\times$ faster than a same-size autoregressive teacher without reasoning ($64\times$ faster than the teacher with reasoning) while maintaining ranking quality on par. On four public benchmarks, a 0.6B SPD student stays within 4% of its 32B teacher's AUC at $44$-$88\times$ lower latency. An autoregressive student trained on the same teacher reaches similar quality but is $14$-$41\times$ slower, so distillation supplies the quality and single-pass decoding supplies the speed. We provide a complete ablation decomposing the contributions of architecture, training signal, and backbone adaptation, and compare against five efficient rerankers.
