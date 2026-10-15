---
title: "On the Limits of Representation-Based Test-Time Adaptation for Multimodal LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19892"
tags: ["MLLM", "测试时适应", "表征对齐"]
---

# On the Limits of Representation-Based Test-Time Adaptation for Multimodal LLMs

证明基于表征的测试时适应无法恢复MLLM在损坏下的性能，原因是其视觉token序列偏移近乎正交、遍布整个嵌入空间。

[阅读原文](https://arxiv.org/abs/2610.19892)

## 内容

arXiv:2610.19892v1 Announce Type: cross
Abstract: Vision-language models suffer significant accuracy drops under common corruptions. While test-time adaptation (TTA) successfully mitigates these shifts in CLIP-like contrastive models, its application to generative multimodal large language models (MLLMs) remains underexplored and uniquely challenging due to their sequential token generation. In this work, we demonstrate that representation-based TTA fails to recover performance in MLLMs. Our experiments reveal that even when violating standard TTA assumptions by leveraging target data offline, sample-blind feature alignment recovers only marginal accuracy. We attribute this failure to the nature of corruption shifts: unlike CLIP-like architectures, which benefit from a shared domain-shift direction within a single pooled classification embedding, MLLM visual token sequence shifts are nearly orthogonal and span the full embedding space.These findings bound what any sample-blind, position-shared correction at a single encoder site can achieve, establishing that representation-space interventions alone might be insufficient to ensure corruption robustness in MLLMs.
