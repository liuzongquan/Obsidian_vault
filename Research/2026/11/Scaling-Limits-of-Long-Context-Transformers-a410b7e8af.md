---
title: "Scaling Limits of Long-Context Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08505"
tags: ["长上下文", "自注意力", "临界尺度"]
---

# Scaling Limits of Long-Context Transformers

推导固定查询下softmax注意力的长上下文极限，给出选择性出现的临界温度尺度与各区间极限分布。

[阅读原文](https://arxiv.org/abs/2605.08505)

## 内容

arXiv:2605.08505v2 Announce Type: replace-cross
Abstract: We study the long-context limit of softmax self-attention with a fixed query and a random context of $n$ i.i.d. keys on the sphere with the intrinsic dimension of the key distribution held fixed, viewing the inverse temperature $\beta\_n$ as the scaling parameter that decides whether attention degenerates into uniform averaging or collapses onto the single closest key. We show that the critical scale at which selectivity emerges is determined by the local exponent of the distance-to-query distribution near zero rather than by global features of the context, and scales like $\beta\_n^\ast \asymp n^{2/(d-1)}$ for uniform keys on $\mathbb{S}^{d-1}$. Furthermore, we characterize the limiting laws of the ordered attention weights and of the attention output across all regimes of $\beta\_n$: a subcritical regime in which the output reduces to a local average around $q$ with explicit deterministic bias and Gaussian fluctuations; a critical regime in which a finite collection of nearest keys retains macroscopic mass without single-key collapse; and a supercritical regime in which all mass concentrates on the closest key. Of notable interest is the subcritical case with identity value matrix where the attention map approximately implements a backward heat equation.
