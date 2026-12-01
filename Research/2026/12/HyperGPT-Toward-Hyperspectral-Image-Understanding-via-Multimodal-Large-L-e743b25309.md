---
title: "HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40521"
tags: ["HyperGPT", "高光谱MLLM", "HyperBench"]
---

# HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models

提出HyperGPT，将高光谱图像按光谱通道视作视频输入MLLM，并发布HyperInstruct与HyperBench。

[阅读原文](https://arxiv.org/abs/2611.40521)

## 内容

arXiv:2611.40521v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) have made substantial advances in visual understanding and natural language interaction, but they make limited use of the rich spectral information in hyperspectral imagery (HSI). Existing models cannot directly process HSI and typically rely on a three-channel input or a compressed spectral representation. Such adaptations weaken fine-grained spectral features and obscure their correspondence with spatial locations, thereby hindering accurate HSI interpretation. We introduce HyperGPT, an MLLM for HSI understanding, together with HyperInstruct (100,918 training QA pairs) and HyperBench (20,000 QA pairs). The dataset comprises 34 fine-grained task groups that assess models' abilities to interpret spectral characteristics, reason about scene semantics and spatial relationships, and infer material composition and abundance. HyperGPT treats HSIs as video data varying along the spectral-channel dimension. It models spectral variation and spatial structure through wavelength-aware spectral positional encoding, spectral-difference residual embeddings, and cross-spectral attention that preserves spatial correspondence. Experimental results show that HyperGPT outperforms existing general-purpose and remote sensing MLLMs on both HyperBench and public benchmarks. Code will be released at https://github.com/Azhenmiddleblock/HyperGPT.
