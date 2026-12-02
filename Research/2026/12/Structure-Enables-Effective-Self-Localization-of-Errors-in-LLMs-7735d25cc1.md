---
title: "Structure Enables Effective Self-Localization of Errors in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02416"
tags: ["Thought-ICS", "错误定位", "自我纠正"]
---

# Structure Enables Effective Self-Localization of Errors in LLMs

提出将推理结构化为离散思考步的Thought-ICS自我纠正框架，已知错误时实现15%至31%纠正提升。

[阅读原文](https://arxiv.org/abs/2602.02416)

## 内容

arXiv:2602.02416v3 Announce Type: replace
Abstract: Self-correction in language models remains elusive. In this work, we explore whether language models can explicitly localize errors in incorrect reasoning, as a path toward building AI systems that can effectively correct themselves. We introduce a prompting method that structures reasoning as discrete, semantically coherent thought steps, and show that models can localize errors more reliably within this structure than in conventional, unstructured chain-of-thought reasoning. Motivated by how the human brain monitors errors at discrete decision points and resamples alternatives, we introduce Iterative Correction Sampling of Thoughts (Thought-ICS), a self-correction framework. Thought-ICS iteratively prompts the model to generate reasoning one discrete and complete thought at a time--where each thought represents a deliberate decision by the model--creating natural boundaries for precise error localization. Upon verification, the model localizes the first erroneous step, and the system backtracks to generate alternative reasoning from the last correct point. When asked to correct reasoning verified as incorrect by an oracle, Thought-ICS achieves 15-31% self-correction lift. In a completely autonomous setting without external verification, it matches or outperforms contemporary self-correction baselines that regenerate the full response.
