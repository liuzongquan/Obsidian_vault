---
title: "Encoder-Free Multimodal LLMs Learn Implicit Encoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24239"
tags: ["无编码器MLLM", "隐式编码器", "Gemma-4"]
---

# Encoder-Free Multimodal LLMs Learn Implicit Encoders

分析Gemma-4 12B等无编码器多模态LLM，发现早期层充当对跨模态上下文不变的隐式编码器。

[阅读原文](https://arxiv.org/abs/2610.24239)

## 内容

arXiv:2610.24239v1 Announce Type: cross
Abstract: We empirically analyze two recently proposed encoder-free multimodal LLMs, Gemma-4 12B and Inkling-Small. Unlike previous multimodal LLMs, these models do not use modality-specific encoders to extract tokenized embeddings representing audio and image input; instead, they directly feed windows of samples, pixels, or spectral features to the Transformer language model. We analyze whether the early layers of these models learn to function similarly to dedicated audio and visual encoders. We find that these early layers do in fact act as ``implicit encoders,'' encoding audio and visual inputs in a way that is largely invariant to their cross-modal context. Furthermore, when performing multimodal reasoning tasks, we show that independently encoding the modalities throughout these early model layers achieves the same accuracy as jointly encoding them from the first layer onwards. Finally, we use layer-wise probing to analyze the salient information captured by the implicit encoders and find their behavior to be similar to several popular encoder models.
