---
title: "When the Weakest Language Keeps Moving: ARMOR-DP for Multilingual BabyLM"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33583"
tags: ["ARMOR-DP", "多语BabyLM"]
---

# When the Weakest Language Keeps Moving: ARMOR-DP for Multilingual BabyLM

论文提出模块化框架ARMOR-DP，诊断表征、曝光、容量与目标压力导致的语种失衡并用分语种验证损失动态调整采样，优于静态中文保护基线。

[阅读原文](https://arxiv.org/abs/2610.33583)

## 内容

arXiv:2610.33583v1 Announce Type: new
Abstract: Multilingual BabyLM systems usually fix language sampling proportions even though the weakest language can change during training. We present ARMOR-DP, a modular framework that diagnoses imbalance arising from representation, exposure, capacity, and objective pressure, and uses per-language validation loss to update sampling. Controlled experiments show that equal character budgets create a severe representation artifact for Chinese; byte-level encoding removes much of it, while static Chinese protection can subsequently make English the weakest language. The dynamic controller tracks these transitions and achieves a better score--balance tradeoff than fixed protection. On official evaluation, curriculum-dynamic checkpoints outperform a matched static Chinese-protective baseline while using fewer Chinese epochs; scaling capacity yields the strongest internal ARMOR-DP system. These results support a simple conclusion: multilingual weakness is a training-time state rather than a fixed property of a language. ARMOR-DP therefore separates diagnosis from intervention, allowing protection to follow the current bottleneck instead of a predetermined language label.
