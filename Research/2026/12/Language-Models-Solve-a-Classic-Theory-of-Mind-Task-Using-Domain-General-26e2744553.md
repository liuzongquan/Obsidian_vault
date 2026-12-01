---
title: "Language Models Solve a Classic Theory-of-Mind Task Using Domain-General Mechanisms for Divergence Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40194"
tags: ["心智理论", "Qwen2.5-14B", "注意力头"]
---

# Language Models Solve a Classic Theory-of-Mind Task Using Domain-General Mechanisms for Divergence Detection

用因果中介分析发现Qwen2.5-14B靠领域通用发散检测机制完成错误信念任务。

[阅读原文](https://arxiv.org/abs/2611.40194)

## 内容

arXiv:2611.40194v1 Announce Type: cross
Abstract: Large Language Models (LLMs) successfully solve tasks that require reasoning about the truth or falsity of an agent's beliefs, classically used to assess whether a system has theory of mind. However, how LLMs solve these tasks remains unclear. Do they deploy circuitry specialized for reasoning about other minds, memorize common false-belief vignette structures and outputs, or rely on more domain-general computations? We investigate this question primarily in Qwen2.5-14B-Instruct, with selected analyses in Gemma-2-27B-it, using causal mediation and representational similarity analyses across matched prompt sets. A population of mid-layer attention heads tracks divergence between a representation and the current state of the world. A distinct population of later-layer heads retrieves the answer token, and the two populations combine compositionally to determine the output. Notably, this signature holds across structurally similar tasks that differ heavily in content: tasks that require no perspective-taking (true vs. false photographs) and tasks that neither describe situations nor use natural language (aliasing vs. copying variables in python code). These findings show the importance of domain-general contributions to classic false-belief performance in LLMs, while leaving open additional belief-specific computations.
