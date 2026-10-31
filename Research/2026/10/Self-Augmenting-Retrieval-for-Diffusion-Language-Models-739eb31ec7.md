---
title: "Self-Augmenting Retrieval for Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.06474"
tags: ["SARDI", "扩散语言模型", "检索增强"]
---

# Self-Augmenting Retrieval for Diffusion Language Models

利用扩散去噪中间态提前暴露的实体引导检索，免训练即达最高4倍吞吐并优于自回归RAG基线。

[阅读原文](https://arxiv.org/abs/2606.06474)

## 内容

arXiv:2606.06474v2 Announce Type: replace-cross
Abstract: Diffusion language models generate text by iteratively denoising an entire response in parallel, holding a noisy draft of the answer at every step. We show that these intermediate states surface salient entities early in the denoising trajectory, making them a useful lookahead signal for retrieval-augmented generation (RAG). We further demonstrate that grounding generation in retrieved evidence sharply reduces inter-token dependence, making RAG particularly well suited to parallel decoding. We exploit both through Self-Augmenting Retrieval for Diffusion Language Models (SARDI), a dynamic RAG framework that uses speculative token predictions to guide retrieval during denoising. SARDI is training-free, retriever-agnostic, and applicable to any reasoning-capable discrete diffusion language model. Across five multi-hop QA benchmarks, SARDI outperforms training-free diffusion and autoregressive retrieval baselines at up to 4x higher throughput.
