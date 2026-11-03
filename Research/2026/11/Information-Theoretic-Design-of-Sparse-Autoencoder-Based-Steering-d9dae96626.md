---
title: "Information-Theoretic Design of Sparse Autoencoder-Based Steering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01378"
tags: ["稀疏自编码器", "激活引导", "JSD"]
---

# Information-Theoretic Design of Sparse Autoencoder-Based Steering

基于SAE特征激活分布的Jensen-Shannon散度构建引导向量，并用于安全相关特征分析。

[阅读原文](https://arxiv.org/abs/2611.01378)

## 内容

arXiv:2611.01378v1 Announce Type: new
Abstract: Sparse autoencoder (SAE)-based activation steering is a lightweight approach for modifying the behavior of large language models (LLMs) by adding small vectors to hidden states during inference. However, designing effective steering interventions remains challenging. In this work, we develop an information-theoretic framework for analyzing SAE activations through empirical feature-firing distributions. The central object of the framework is the Jensen--Shannon divergence (JSD) between such firing distributions, which quantifies how far a generated or intervened state deviates from a dataset-induced target distribution. Based on an analytic divergence response for virtually shifted states, we construct steering vectors toward the target firing distribution. The same divergence can also be used to monitor deviation from another empirical distribution, such as a general valid-language distribution. We demonstrate the effectiveness of the steering in a question-mode generation task study. We further use teacher-forced pulse experiments to show that local interventions induce structured downstream JSD responses in later layers, and apply the framework to a safety-related target--contrast response setting for feature analysis.
