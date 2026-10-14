---
title: "Strengthening Target-Language Features: SAE-Based Steering for Multilingual Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.04904"
tags: ["稀疏自编码器", "多语言引导", "推理期"]
---

# Strengthening Target-Language Features: SAE-Based Steering for Multilingual Inference

提出用稀疏自编码器增强目标语言特征的推理期引导法，XCOPA提升11.28点。

[阅读原文](https://arxiv.org/abs/2608.04904)

## 内容

arXiv:2608.04904v3 Announce Type: replace
Abstract: Multilingual large language models exhibit substantial performance differences across languages, while existing adaptation methods often require parameter updates and considerable multilingual training data. We propose an inference-time multilingual steering method that uses pretrained sparse autoencoders to identify and strengthen target-language-related features. Using multilingual parallel sentences, we compare SAE activations across languages and select a small number of layer-specific features associated with each target language. These features are decoded into steering signals and injected into the model's hidden states without additional training. Experiments with Gemma-3-12B-it show macro-average accuracy improvements of 11.28 percentage points on XCOPA, 4.11 points on XNLI, and 7.84 points on PAWS-X. Additional evaluation with Qwen2.5-7B-Instruct yields a macro-average improvement of 3.33 percentage points on XCOPA.
