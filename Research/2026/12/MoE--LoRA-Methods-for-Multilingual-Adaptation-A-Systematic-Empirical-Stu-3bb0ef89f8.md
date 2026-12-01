---
title: "MoE--LoRA Methods for Multilingual Adaptation: A Systematic Empirical Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23158"
tags: ["MoE-LoRA", "多语言适配", "低资源语言"]
---

# MoE--LoRA Methods for Multilingual Adaptation: A Systematic Empirical Study

在200种语言上跑146次训练对比8种LoRA方法，发现LoRA稳定提升翻译但普遍损害阅读理解，低资源语言受益最大。

[阅读原文](https://arxiv.org/abs/2611.23158)

## 内容

arXiv:2611.23158v3 Announce Type: replace
Abstract: Routed low-rank adapters offer a parameter-efficient means to improve the performance of large language models (LLMs) across tasks. Hence, it is assumed that they can also be used to improve the support of low-resource languages in LLMs, which currently serve English far better than the thousands of other languages spoken worldwide. However, this assumption has never been verified empirically under a shared multilingual evaluation protocol. We address exactly this gap by comparing eight low-rank adaptation (LoRA) methods on a frozen base model, using 146 training runs across 200 unique languages and more than 10,000 evaluations. Our results suggest that a reduced-scale search can identify viable configurations of LoRA methods but does not reliably predict their relative performance, as the top-ranking configuration is never best at scale. LoRA reliably improves language-model fit on translation data, consistently degrades reading comprehension, and benefits low-resource languages most. These findings suggest that LoRA methods should be regarded as targeted tools rather than general-purpose means for improving the multilingual capabilities of LLMs.
