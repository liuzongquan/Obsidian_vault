---
title: "RangeSWA: Training-Free Length Extrapolation for Continuous Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42084"
tags: ["RangeSWA", "长度外推", "扩散语言模型"]
---

# RangeSWA: Training-Free Length Extrapolation for Continuous Diffusion Language Models

提出RangeSWA，无训练地将局部滑窗、远块摘要与动态检索结合，用于连续扩散语言模型长度外推，降低困惑度与重复率。

[阅读原文](https://arxiv.org/abs/2610.42084)

## 内容

arXiv:2610.42084v1 Announce Type: new
Abstract: Continuous diffusion language models show promising potential in text generation tasks, but are prone to problems such as text repetition, semantic drift, and generation quality degradation when the generation length exceeds the training length. To address these challenges, we propose RangeSWA, a training-free length extrapolation method. The method combines local sliding-window attention, remote block summaries, and dynamic content retrieval to preserve local details and support long-range context access. In addition, generation degradation caused by length extrapolation is mitigated through positional remapping, conditioning attention correction, and denoising-stage-adaptive window scheduling. We conducted experiments on multiple continuous diffusion language models, and the results show that RangeSWA can effectively reduce generative perplexity and text repetition rates in long-text generation.
