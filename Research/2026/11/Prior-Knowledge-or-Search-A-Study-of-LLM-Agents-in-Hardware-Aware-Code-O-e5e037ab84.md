---
title: "Prior Knowledge or Search? A Study of LLM Agents in Hardware-Aware Code Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19782"
tags: ["内核优化", "LLM智能体", "先验依赖"]
---

# Prior Knowledge or Search? A Study of LLM Agents in Hardware-Aware Code Optimization

三项受控实验表明，代码优化中的LLM智能体主要依赖预训练先验而非环境反馈，提供输入规模信息无显著影响，TVM IR反馈下甚至退化。

[阅读原文](https://arxiv.org/abs/2605.19782)

## 内容

arXiv:2605.19782v2 Announce Type: replace
Abstract: LLM discovery and optimization systems are increasingly applied across domains, implementing a common propose-evaluate-revise loop. Such optimization or discovery progresses via context conditioning on received feedback from an environment. However, as modern LLM agents are increasingly complex in their structure, it is difficult to evaluate which components contribute the most, and when and how this exploration may fail. We answer these questions through three controlled experiments. Our findings: (1) In pure black-box optimization, LLMs act as greedy optimizers. (2) In zero-shot kernel generation, providing explicit input-size information has no measurable effect, models converge to the same kernel parameters regardless of size or temperature, as though the size instruction were invisible. Moreover, when tasked to perform kernel optimization for uncommon kernel sizes, performance sharply degrades regardless of the language used. (3) In feedback-loop kernel optimization, CUDA improves monotonically under iterative feedback, while TVM IR actively degrades, which demonstrates that kernel optimization degrades when models operate with low-density language. Our results conclude that LLMs in code optimization tasks highly depend on pretrained priors rather than provided feedback or agentic structure.
