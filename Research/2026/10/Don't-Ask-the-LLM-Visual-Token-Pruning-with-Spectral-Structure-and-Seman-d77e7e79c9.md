---
title: "Don't Ask the LLM: Visual Token Pruning with Spectral Structure and Semantic Relevance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38303"
tags: ["ST-Pruner", "视觉Token剪枝", "LLaVA-NeXT"]
---

# Don't Ask the LLM: Visual Token Pruning with Spectral Structure and Semantic Relevance

提出免训练的前置视觉token剪枝框架，融合谱显著性与图文相似度，仅保留11.1%的token达到95%性能，并在LLaVA-NeXT上加速3.2倍。

[阅读原文](https://arxiv.org/abs/2610.38303)

## 内容

arXiv:2610.38303v1 Announce Type: new
Abstract: Large vision-language models (LVLMs) represent images and videos as long visual-token sequences, substantially increasing inference costs. These costs motivate visual-token pruning, whose effectiveness depends on both what signal is used for selection and when that signal becomes available. Our analysis reveals complementary limitations: visual-side [CLS] attention produces scattered, background-biased selections under aggressive compression, while stronger query-conditioned signals become available after substantial computation within the large language model (LLM). This raises a natural question: can structurally coherent, query-aware token selection be performed before consulting the LLM? We therefore propose ST-Pruner (Spectral-Textual Pruner), a training-free framework for pre-LLM visual-token selection. It combines attention-independent spectral saliency with inverted patch-text similarity through parameter-free multiplicative fusion. Across diverse LVLMs, ST-Pruner retains over 95% of full-token performance using at most 11.1% of visual tokens and achieves a 3.2x end-to-end speedup on LLaVA-NeXT. Code is available at https://github.com/sejong-rcv/ST-Pruner.
