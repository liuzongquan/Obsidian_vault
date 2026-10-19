---
title: "The Chameleon's Limit: Investigating Persona Collapse and Homogenization in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.24698"
tags: ["人格坍缩", "群体多样性", "多智能体模拟"]
---

# The Chameleon's Limit: Investigating Persona Collapse and Homogenization in Large Language Models

在八个LLM上定义并量化人格坍缩，用覆盖度、均匀度与复杂度三项指标揭示保真度与多样性之间的权衡。

[阅读原文](https://arxiv.org/abs/2604.24698)

## 内容

arXiv:2604.24698v2 Announce Type: replace
Abstract: Large language models (LLMs) have powered multi-agent simulations such as survey respondents or application users. However, LLMs lack the population-level diversity required by these simulations---responses from LLMs with detailed human profiles cluster into classes, unlike human responses that uniformly fill the entire space. In this paper, we formalize this as Persona Collapse and quantify its population-level structure with three diagnostic metrics: Coverage (how much of the persona space is occupied), Uniformity (how evenly agents spread across it), and Complexity (how rich the resulting behaviors are). Across eight LLMs on personality (BFI-44), moral reasoning, and self-introduction, persona collapse is universal but task-dependent: CoSER-Llama-8B collapses the most in personality while being the most diverse in moral reasoning. Moreover, sampling more personas cannot mitigate the collapse. We further show a fidelity--diversity tradeoff: the models with the highest per-persona fidelity produce the most polarized populations. Finally, persona-targeted fine-tuning further narrows the population instead of diversifying it.
