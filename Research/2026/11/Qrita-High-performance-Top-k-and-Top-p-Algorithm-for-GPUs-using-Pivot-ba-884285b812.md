---
title: "Qrita: High-performance Top-k and Top-p Algorithm for GPUs using Pivot-based Truncation and Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.01518"
tags: ["Qrita", "Top-k采样", "vLLM"]
---

# Qrita: High-performance Top-k and Top-p Algorithm for GPUs using Pivot-based Truncation and Selection

提出基于枢轴截断的GPU Top-k/Top-p算法Qrita，服务吞吐提升1.4倍、显存减半，已成vLLM默认采样器。

[阅读原文](https://arxiv.org/abs/2602.01518)

## 内容

arXiv:2602.01518v3 Announce Type: replace
Abstract: Despite their importance in model sampling, efficient implementation of Top-k and Top-p algorithms poses a significant challenge as model vocabularies grow with every new model release. Existing approaches often rely on sorting, which incurs significant computation and memory overhead on GPUs, or on stochastic approaches that alter the algorithm's output. In this work, we propose Qrita, an efficient Top-k and Top-p algorithm based on a pivot-based truncation and selection. Qrita leverages pivot-based search for both Top-k and Top-p with two key techniques: 1. Gaussian-based $\sigma$-truncation, which greatly reduces the search space of the vocabulary, and 2. Quaternary pivot search with duplication handling, which halves the number of pivot search iterations and guarantees deterministic output. We implement Qrita using Triton and evaluate its performance against the Top-k and Top-p kernels of high-performance LLM execution engines such as SGLang and FlashInfer, improving end-to-end serving throughput up to 1.4$\times$ with half the memory usage, while providing the same output of stable sort-based Top-k and Top-p algorithms. Qrita is now the default Triton Top-k and Top-p sampler of vLLM, and its implementation is available at https://github.com/vllm-project/vllm/blob/main/vllm/v1/sample/ops/topk\_topp\_triton.py.
