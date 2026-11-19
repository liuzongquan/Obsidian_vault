---
title: "Measuring and Charging for Retained Context in Long-Context LLM Services"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24071"
tags: ["长上下文", "缓存命中", "计费"]
---

# Measuring and Charging for Retained Context in Long-Context LLM Services

提出三层框架衡量长上下文服务中保留上下文的计费权重，实测缓存命中在65K token时降低超两个数量级计算成本。

[阅读原文](https://arxiv.org/abs/2611.24071)

## 内容

arXiv:2611.24071v1 Announce Type: cross
Abstract: Long-context large language model (LLM) services charge for repeated context, yet billing weights need not reflect its contribution to answer quality. We present a three-layer framework separating content relevance, observable proxies and auditable positional weights. Context-ablation experiments show that relevance dominates position and that distance-decay families do not outperform a relevance-only baseline. A measured serving stack shows that cache hits reduce repeated-prefix compute cost by over two orders of magnitude at 65,536 tokens, while cold resends constrain sustainable discounts. Cross-provider measurements separate cache value from tokenisation and list-price differences. Calibrated simulations reduce the 99th percentile of session charges by 31-42%, although revenue-matched nonlinear tariffs achieve similar reductions and median charges increase. The framework provides a bounded per-token accounting rule and measured deployment constraints, rather than a validated utility estimator.
