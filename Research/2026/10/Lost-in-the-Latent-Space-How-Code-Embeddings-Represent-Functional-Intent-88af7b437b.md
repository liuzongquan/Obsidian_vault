---
title: "Lost in the Latent Space: How Code Embeddings Represent Functional Intent and Implementation Fidelity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39519"
tags: ["代码嵌入", "功能抽象", "实现保真"]
---

# Lost in the Latent Space: How Code Embeddings Represent Functional Intent and Implementation Fidelity

实证研究14个代码嵌入模型，发现抽象与保真存在张力，单一通用代码表征难以同时满足两类分析需求。

[阅读原文](https://arxiv.org/abs/2610.39519)

## 内容

arXiv:2610.39519v1 Announce Type: cross
Abstract: Code embedding models have become a key building block for many software engineering applications, yet their internal representations remain poorly understood. Existing evaluations tend to focus on downstream task performance, offering limited insight into whether a single embedding can support both functional abstraction and implementation-sensitive analysis. To address this gap, we present a large-scale empirical study of 14 state-of-the-art code embedding models. We evaluate their representational behavior through three complementary analyses: supervised probing for functional abstraction and implementation fidelity, zero-shot retrieval experiments to assess geometric similarity, and controlled perturbation experiments that measure embedding responses to semantics-preserving code transformations. The results reveal a consistent abstraction-fidelity tension: models that better preserve stylistic and structural signals tend to do so at the expense of semantic generalization, while models with similar retrieval performance can nevertheless respond very differently to the same implementation changes. Overall, our findings suggest that a single universal code representation remains out of reach, motivating more representation-aware evaluation, selection, and deployment of code embedding models in software engineering.
