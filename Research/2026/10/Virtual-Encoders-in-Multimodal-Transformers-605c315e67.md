---
title: "Virtual Encoders in Multimodal Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.26513"
tags: ["Virtual Encoder", "多模态Transformer", "感知表征"]
---

# Virtual Encoders in Multimodal Transformers

发现无独立感知编码器的多模态模型会在自身早中层自发形成虚拟编码器，构建可供下游语言模型使用的感知表征。

[阅读原文](https://arxiv.org/abs/2609.26513)

## 内容

arXiv:2609.26513v3 Announce Type: replace
Abstract: Multimodal language models traditionally rely on dedicated perceptual encoders to construct task-usable representations. More integrated architectures have recently emerged, which instead expose the shared transformer to lightly projected patches, audio frames, or discrete visual tokens. Where does this encoding happen when such representations are not provided? We find that the transformer can internalize this missing computation, constructing task-usable perceptual representations within its own early-to-middle layers before the downstream language model. We call this computational structure a Virtual Encoder. Across linear probing, similarities to perceptual encoders, and causal analyses, we identify signatures of this structure in models that receive perceptual tokens without continuous encoder-derived features. These analyses also suggest that the boundary between perception and language processing need not coincide within an architectural module. Instead, encoder-like computation can emerge as a functional regime within a shared transformer, providing a new perspective for understanding where and how multimodal models process perception.
