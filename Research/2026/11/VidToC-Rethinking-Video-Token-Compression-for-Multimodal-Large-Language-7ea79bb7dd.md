---
title: "VidToC: Rethinking Video Token Compression for Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25574"
tags: ["VidToC", "视频Token压缩", "MLLM评测"]
---

# VidToC: Rethinking Video Token Compression for Multimodal Large Language Models

提出VidToC受控评测框架，比较多种视频token压缩算法在不同骨干与训练设置下的表现差异。

[阅读原文](https://arxiv.org/abs/2611.25574)

## 内容

arXiv:2611.25574v1 Announce Type: new
Abstract: Extending multimodal large language models (MLLMs) from images to videos faces substantial memory and latency challenges due to the massive number of visual tokens. These challenges have driven the development of numerous visual token compression methods and more efficient LLM architectures. However, existing compression methods are often evaluated with different training setups, tasks, and models, making fair comparison difficult. Meanwhile, the growing use of hybrid Mamba-Transformer architectures raises questions about whether compression strategies transfer across backbones. We present VidToC, a controlled evaluation framework for representative compression algorithms, LLM backbones, and time encoding strategies, covering training-free and fine-tuned settings on three complementary video understanding tasks. Our results reveal task-dependent compression behavior and characterize the effects of compression placement, time encoding, and backbone choice. These findings provide empirical guidance for designing and selecting video token compression strategies across tasks and training settings.
