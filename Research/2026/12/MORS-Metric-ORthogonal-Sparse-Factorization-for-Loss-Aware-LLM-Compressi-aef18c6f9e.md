---
title: "MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04379"
tags: ["MORS", "稀疏字典", "模型压缩"]
---

# MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression

提出损失感知稀疏字典学习框架MORS，将Kronecker因子化Fisher信息纳入分解与分配，优于SVD类压缩基线。

[阅读原文](https://arxiv.org/abs/2612.04379)

## 内容

arXiv:2612.04379v1 Announce Type: cross
Abstract: Sparse dictionary learning has shown advantages over SVD-based compression by providing a more flexible weight representation, yet loss-aware formulations have remained largely confined to low-rank methods. We introduce $\mathbf{MORS}$, a loss-aware sparse dictionary learning framework that incorporates second-order information from a Kronecker-factored empirical Fisher approximation into both the factorization objective and compression allocation. MORS optimizes the factorization directly in the original weight domain while constraining the dictionary to be orthogonal under the activation-side curvature metric. The general formulation supports full output-side curvature, while a diagonal surrogate decouples sparse support selection and admits efficient closed-form updates. Across diverse model families and compression ratios, MORS consistently outperforms strong SVD-based baselines, establishing loss-aware sparse dictionary compression as a competitive alternative to low-rank factorization.
