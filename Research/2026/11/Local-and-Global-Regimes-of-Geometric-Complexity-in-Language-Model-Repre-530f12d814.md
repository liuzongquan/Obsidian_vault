---
title: "Local and Global Regimes of Geometric Complexity in Language Model Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.14361"
tags: ["内在维度", "词汇多样性", "表征几何"]
---

# Local and Global Regimes of Geometric Complexity in Language Model Representations

研究词汇多样性对语言模型表示内在维度估计的影响，发现低多样性时唯一末词更少者ID更高、高多样性时反转，并给出转折点的解析公式。

[阅读原文](https://arxiv.org/abs/2608.14361)

## 内容

arXiv:2608.14361v2 Announce Type: replace
Abstract: Intrinsic dimensionality (ID) is widely used to probe the representational complexity of language models, but it remains unclear whether ID differences reflect properties of language itself or unchecked characteristics of the underlying dataset. In this paper, we focus specifically on how lexical diversity, the number of unique last-token items present in a dataset, affects ID estimates of that dataset. We find a scale-dependent transition between two regimes: at low lexical diversity, conditions with fewer unique final words produce higher ID, while at high lexical diversity, this ordering reverses, and conditions with more unique words produce higher ID. We derive an exact, parameter-free formula for the point at which this reversal occurs, which matches the observed transition point at every scale tested. On the one hand, our results highlight how care must be taken when interpreting the intrinsic dimensionality of a set of representations as a straightforward cue of their complexity. On the other hand, our discovery of the two ID regimes reveals a general principle of organisation of linguistic data in LLMs that sheds new light on their inner manifold structures.
