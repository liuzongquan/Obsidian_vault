---
title: "T2D: Target-to-Draft Model Pruning & Adaptation for Efficient Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34103"
tags: ["投机解码", "结构化剪枝", "T2D"]
---

# T2D: Target-to-Draft Model Pruning & Adaptation for Efficient Speculative Decoding

论文提出T2D框架，用延迟感知结构化剪枝与知识蒸馏从目标模型直接构造草稿模型，最高剪掉92%参数并保持投机解码性能，可与其他对齐方法插拔组合。

[阅读原文](https://arxiv.org/abs/2610.34103)

## 内容

arXiv:2610.34103v1 Announce Type: new
Abstract: Speculative decoding significantly accelerates autoregressive text generation in Large Language Models (LLMs), but its efficacy depends largely on two key factors: the distributional alignment between the draft and the target model, and the draft model's latency during inference. However, existing approaches typically utilize independently pretrained small draft models or seek to prune the target model to a manually chosen architecture, thereby failing to explicitly balance the trade-off between draft model alignment and token generation efficiency. To address this gap, we formulate draft model design as an optimization problem and propose T2D, a framework that constructs draft models directly from the target model using latency-aware structured pruning and knowledge distillation. In this manner, T2D obtains draft models that are jointly optimized for both measured inference latency and cross-entropy loss on the target model's responses, resulting in superlative speculative decoding performance. Through extensive experiments on multi-domain speculative decoding benchmarks and across several target model families of differing scale, we demonstrate how T2D prunes up to 92\% of the target model to obtain highly performant draft models compared to competitive baselines. Moreover, draft models obtained via T2D can also be utilized by other speculative decoding token-alignment and knowledge distillation methods in a plug-and-play fashion, leading to further gains. Our findings underscore the importance of jointly navigating the draft model architecture-alignment frontier to unlock the full potential of speculative decoding for LLMs.
