---
title: "LLM Hallucination Detection via Low-rank Multilinear Decomposition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36191"
tags: ["LOTUS", "幻觉检测", "低秩分解"]
---

# LLM Hallucination Detection via Low-rank Multilinear Decomposition

提出LOTUS多线性低秩分解框架，从隐状态提取紧凑表示训练轻量幻觉分类器，多模型多基准优于基线。

[阅读原文](https://arxiv.org/abs/2610.36191)

## 内容

arXiv:2610.36191v1 Announce Type: new
Abstract: Large language models (LLMs) frequently generate fluent yet factually incorrect responses, raising concerns about their reliability. Recent hallucination detectors increasingly exploit internal representations, but extracting informative signals from high-dimensional hidden states remains challenging. Existing approaches often rely on selected activations or pooling-based compression, potentially overlooking discriminative information distributed across Transformer layers, feature modes, and tokens. We propose LOTUS (Low-rank Order-statistic TUcker-based Subspace learning), a multilinear low-rank decomposition framework for hallucination detection that extracts compact representations from LLM hidden states while reducing dependence on labeled data. Our approach first summarizes variable-length token representations using complementary statistical descriptors that capture peak activations, activation distributions, and cross-layer changes. We then leverage low-rank multilinear decomposition to extract compact representations that capture the underlying structure of LLM hidden states, which are subsequently used to train a lightweight hallucination classifier. Experiments across multiple LLMs and question-answering benchmarks demonstrate improved hallucination detection performance over recent state-of-the-art baselines.
