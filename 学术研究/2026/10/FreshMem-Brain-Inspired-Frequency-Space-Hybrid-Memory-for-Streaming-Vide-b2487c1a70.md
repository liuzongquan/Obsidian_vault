---
title: "FreshMem: Brain-Inspired Frequency-Space Hybrid Memory for Streaming Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.01683"
tags: ["FreshMem", "流式视频理解", "频率记忆"]
---

# FreshMem: Brain-Inspired Frequency-Space Hybrid Memory for Streaming Video Understanding

提出FreshMem频率-空间混合记忆网络，免训练提升Qwen2-VL在StreamingBench等基准3个指标。

[阅读原文](https://arxiv.org/abs/2602.01683)

## 内容

arXiv:2602.01683v2 Announce Type: replace-cross
Abstract: Transitioning Multimodal Large Language Models (MLLMs) from offline to online streaming video understanding is essential for continuous perception. However, existing methods lack flexible adaptivity, leading to irreversible detail loss and context fragmentation. To resolve this, we propose FreshMem, a Frequency-Space Hybrid Memory network inspired by the brain's logarithmic perception and memory consolidation. FreshMem reconciles short-term fidelity with long-term coherence through two synergistic modules: Multi-scale Frequency Memory (MFM), which projects overflowing frames into representative frequency coefficients, complemented by residual details to reconstruct a global historical "gist"; and Space Thumbnail Memory (STM), which discretizes the continuous stream into episodic clusters by employing an adaptive compression strategy to distill them into high-density space thumbnails. Extensive experiments show that FreshMem significantly boosts the Qwen2-VL baseline, yielding gains of 5.20%, 4.52%, and 2.34% on StreamingBench, OV-Bench, and OVO-Bench, respectively. As a training-free solution, FreshMem outperforms several fully fine-tuned methods, offering a highly efficient paradigm for long-horizon streaming video understanding.
