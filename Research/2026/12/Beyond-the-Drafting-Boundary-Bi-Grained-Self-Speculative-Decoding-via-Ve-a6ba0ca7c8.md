---
title: "Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05672"
tags: ["Bi-SSD", "自投机解码", "动态路由"]
---

# Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets

提出免训练双粒度自投机解码，在目标模型内搜索验证器对齐的草稿子网以提升吞吐。

[阅读原文](https://arxiv.org/abs/2612.05672)

## 内容

arXiv:2612.05672v1 Announce Type: new
Abstract: With the widespread deployment of large language models (LLMs) in long-sequence generation, the core optimization objective is shifting from solely improving model quality to balancing generation performance with autoregressive decoding efficiency. Existing self-speculative decoding methods address this challenge by reusing the target model as its own drafter; however, most designs rely on coarse-grained depth or module shortcuts, leaving substantial fine-grained computational redundancy on the draft side underutilized. To this end, we propose training-free bi-grained self-speculative decoding(Bi-SSD), a framework that achieves fine-grained optimization of draft-side computation by searching for verifier-aligned draft subnets within the unchanged target model. Specifically, we first perform analysis at both the block level and the MLP channel level to evaluate their impact on verifier acceptance rate and actual inference latency, based on which we construct draft subnets. Bi-SSD then jointly searches and materializes candidate draft subnets, determines whether to enable compensation based on validation set performance, and selects effective subnets according to the actual acceptance rate and inference speed observed during draft-verification processes. Finally, we introduce probe aware dynamic routing (PADR), which adaptively selects among candidate dynamic draft subnets, and integrates it with exact batched verification to improve inference throughput while preserving the output distribution of the target model. Experimental results demonstrate that Bi-SSD effectively reduces redundant computation on the draft side and improves practical inference throughput, achieving exact verification with the full target model without requiring additional training or introducing an independent draft model.
