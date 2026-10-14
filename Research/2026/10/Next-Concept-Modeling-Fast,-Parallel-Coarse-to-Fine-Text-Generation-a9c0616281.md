---
title: "Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14162"
tags: ["扩散语言模型", "并行生成", "NCM"]
---

# Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text Generation

提出由粗到细的NCM框架，用多尺度残差VQ-VAE与逐层并行生成，在LM1B上困惑度优于最强扩散LM且快21倍，OpenWebText快10倍。

[阅读原文](https://arxiv.org/abs/2610.14162)

## 内容

arXiv:2610.14162v1 Announce Type: cross
Abstract: Diffusion language models (DLMs) offer parallel sampling for faster generation than autoregressive models, an increasingly important advantage as inference becomes a dominant computational workload. However, DLMs degrade quickly with fewer sampling steps, process the full sequence at every step, and require many passes over the dataset to reach good quality. We introduce Next-Concept Modeling (NCM), a two-stage, coarse-to-fine framework: a multiscale residual VQ-VAE encodes text into a hierarchy of discrete codes, and a transformer generates one level at a time, predicting all codes within a level in parallel. At matched parameter scales, NCM achieves better generative perplexity than the strongest DLM baseline on LM1B while running $21\times$ faster. On OpenWebText, NCM is competitive with the strongest DLM while running $10\times$ faster; on XSum, it matches the strongest DLM's ROUGE-L while being $31\times$ faster. On the reasoning task of Sudoku, NCM outperforms autoregressive and diffusion baselines across all difficulty levels, using fewer function evaluations. On the reasoning task of Sudoku, NCM outperforms autoregressive and diffusion baselines across all difficulty levels, using fewer function evaluations.
