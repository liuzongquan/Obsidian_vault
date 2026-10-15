---
title: "Latent Preference Modeling for Multi-Session Personalized Tool Calling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17886"
tags: ["个性化工具调用", "MPT基准", "PRefine"]
---

# Latent Preference Modeling for Multi-Session Personalized Tool Calling

提出多会话个性化工具调用基准MPT共4695个实例与测试时记忆方法PRefine，通过生成-验证-精化循环维护用户潜在偏好假设。

[阅读原文](https://arxiv.org/abs/2604.17886)

## 内容

arXiv:2604.17886v3 Announce Type: replace
Abstract: Users often omit essential details in their requests to LLM-based agents, resulting in under-specified inputs for tool use. This poses a fundamental challenge for tool-augmented agents, as API execution typically requires complete arguments, highlighting the need for personalized tool calling. To study this problem, we present Multi-Session Personalized Tool Calling (MPT), a benchmark comprising 4,695 instances over 459 multi-session interaction histories that cover three challenges: Preference Recall, Induction, and Transfer. We further propose PRefine, a test-time memory method that maintains the user's latent preference as a textual hypothesis revised through a generate--verify--refine loop. Across five LLMs, existing memory systems often fail to improve on full-history prompting; PRefine outperforms all baselines and alone surpasses it on Preference Transfer. These results indicate that memory for personalized agents must abstract behavior into preferences, rather than simply archive it.
