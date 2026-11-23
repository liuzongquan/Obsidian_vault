---
title: "Model the Annotation, Not the Noise: Semantic Annotation-Channel Prompt Learning against Noisy Labels"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26702"
tags: ["SACP", "噪声标签", "提示学习"]
---

# Model the Annotation, Not the Noise: Semantic Annotation-Channel Prompt Learning against Noisy Labels

提出建模标注生成通道的语义感知提示学习框架，在Food101N等噪声标签基准上取得SOTA。

[阅读原文](https://arxiv.org/abs/2611.26702)

## 内容

arXiv:2611.26702v1 Announce Type: cross
Abstract: Parameter-efficient prompt learning has become a cornerstone for adapting pre-trained vision-language models (VLMs), yet it remains highly vulnerable to label noise in few-shot Web and retrieval scenarios. Existing noise robust methods typically rely on hard sample selection or deterministic label correction, which discard valuable semantic ambiguity and overlook how observed annotations are actually generated. To bridge this gap, we reformulate noisy prompt learning through the perspective of data generation, proposing SACP, a Semantic-aware Annotation Channel-based Prompt learning framework. Instead of suppressing noise heuristically, SACP decouples latent clean-label prediction from instance-dependent annotation generation. By integrating frozen VLM semantic priors with lightweight visual residuals, SACP constructs a structured annotation channel optimized via generalized expectation-maximization with soft posteriors. Furthermore, a posterior-aware memory is introduced to preserve label uncertainty during test-time inference. Extensive experiments across different synthetic benchmarks and the real-world noisy Food101N dataset demonstrate that SACP achieves state-of-the-art performance against its counterparts in different label noise patterns, especially under severe asymmetric noise.
