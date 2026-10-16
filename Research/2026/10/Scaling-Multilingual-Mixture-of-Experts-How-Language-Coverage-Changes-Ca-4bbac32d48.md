---
title: "Scaling Multilingual Mixture-of-Experts: How Language Coverage Changes Capacity and Compute Allocation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20247"
tags: ["多语言MoE", "缩放定律", "专家数"]
---

# Scaling Multilingual Mixture-of-Experts: How Language Coverage Changes Capacity and Compute Allocation

论文提出重复感知的联合缩放定律，发现32专家可将语言覆盖从12扩至200的损失惩罚相较稠密模型降低83%。

[阅读原文](https://arxiv.org/abs/2610.20247)

## 内容

arXiv:2610.20247v2 Announce Type: replace
Abstract: Multilingual models share capacity across languages, so adding languages can hurt performance on existing ones. Mixture-of-experts models expand this capacity with little additional per-token computation. Given this extra capacity, does adding experts reduce what each additional language costs? To answer this question, we propose a repetition-aware joint scaling law relating number of active parameters, training tokens per language, number of experts, and language coverage. Fitted on 26,300 per-language loss observations from 64 pretrained configurations, our law reduces prediction error on held-out configurations by 28% relative to the strongest evaluated baseline. At matched number of active parameters and training tokens per language, 32 experts reduce the loss penalty of expanding from 12 to 200 languages by 83% compared with a dense model. Our law further shows that broader language coverage favors more experts across a wider range of compute budgets, guiding capacity allocation as multilingual models scale.
