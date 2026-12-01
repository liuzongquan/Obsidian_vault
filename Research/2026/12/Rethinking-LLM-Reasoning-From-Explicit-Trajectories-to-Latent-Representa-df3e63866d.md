---
title: "Rethinking LLM Reasoning: From Explicit Trajectories to Latent Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40388"
tags: ["LRT", "潜空间推理", "效率提升"]
---

# Rethinking LLM Reasoning: From Explicit Trajectories to Latent Representations

提出Latent Reasoning Tuning，用轻量推理网络单次前向生成潜向量替代逐步文本推理，性能超Qwen3混合推理。

[阅读原文](https://arxiv.org/abs/2611.40388)

## 内容

arXiv:2611.40388v1 Announce Type: new
Abstract: Large Language Models (LLMs) have achieved impressive performance on complex tasks by generating human-like, step-by-step rationales, referred to as reasoning trajectory, before arriving at final answers. However, the length of these reasoning trajectories often far exceeds that of the final answers, which incurs substantial inference costs even for relatively simple tasks. Advanced methods typically attempt to compress reasoning trajectory length through post-training, but they remain decoding-intensive and fail to inherently mitigate the efficiency challenge. In this work, we challenge the necessity of generating full reasoning trajectories and empirically demonstrate that LLMs can generate accurate answers using only fragmental reasoning paths, without relying on complete token-by-token sequences. To this end, we propose a novel Latent Reasoning Tuning (LRT) framework, which empowers LLMs to perform reasoning using implicit, compact, learnable representations instead of explicit textual trajectories. Technically, LRT replaces the costly autoregressive generation of reasoning steps with a single forward pass through a lightweight reasoning network, which generates latent vectors that encapsulate the necessary reasoning logic and condition the LLM to produce the final answer. Experiments on mathematical and out-of-domain benchmarks demonstrate that our LRT consistently outperforms relevant efficient reasoning methods. Moreover, by transforming explicit reasoning into latent reasoning, our approach surpasses the state-of-the-art Qwen3 hybrid reasoning framework. Code is available at https://github.com/MobiusDai/LRT .
