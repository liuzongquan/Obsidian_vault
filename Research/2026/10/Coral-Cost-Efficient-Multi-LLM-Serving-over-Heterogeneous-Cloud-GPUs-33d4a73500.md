---
title: "Coral: Cost-Efficient Multi-LLM Serving over Heterogeneous Cloud GPUs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.04357"
tags: ["Coral", "多LLM服务", "异构GPU"]
---

# Coral: Cost-Efficient Multi-LLM Serving over Heterogeneous Cloud GPUs

Coral面向异构云GPU的多LLM服务，联合优化资源分配与副本策略，服务成本最高降2.79倍。

[阅读原文](https://arxiv.org/abs/2605.04357)

## 内容

arXiv:2605.04357v2 Announce Type: replace-cross
Abstract: The landscape of large language models (LLMs) has become increasingly fragmented, with no single model dominating the field. Meanwhile, cloud providers offer a diverse array of mid-tier and older-generation GPUs. These heterogeneous resources provide better availability and deliver comparable performance-per-dollar to top-tier hardware. To efficiently harness these GPUs for concurrent multi-LLM serving, we introduce Coral: an adaptive, heterogeneity-aware serving system. The key idea behind Coral is the joint optimization of resource allocation and replica serving strategies across all models. To keep pace with shifting throughput demands and resource availability, Coral employs a lossless, two-stage decomposition. This approach preserves joint optimality while reducing online solve times from hours to mere tens of seconds. Evaluations across 6 models and 20 GPU configurations demonstrate that Coral reduces serving costs by up to 2.79$\times$ compared to the strongest baseline, while delivering up to 2.39$\times$ higher goodput under scarce resource constraints.
